# MVP: розгортання AsciiArtify через ArgoCD

## Мета

Розгорнути MVP застосунку на інфраструктурі, підготовленій на етапах [Concept](Concept.md) та [PoC](POC.md):
створити в ArgoCD застосунок, який відстежує Git-репозиторій продукту, та налаштувати автоматичну синхронізацію.

| Компонент | Значення |
|---|---|
| Кластер | k3d (k3s v1.35.5), 2 вузли |
| GitOps | ArgoCD v3.6.4 |
| Репозиторій застосунку | [ArtemKuliniak/go-demo-app](https://github.com/ArtemKuliniak/go-demo-app) (fork [den-vasyliev/go-demo-app](https://github.com/den-vasyliev/go-demo-app)) |
| Формат розгортання | Helm-чарт, каталог `helm/` |
| Namespace | `demo` |

## Архітектура застосунку

Застосунок складається з мікросервісів, які спілкуються через NATS. Зовнішній доступ іде через API-шлюз Ambassador:

| Шлях | Сервіс | Призначення |
|---|---|---|
| `/api/` | `demo-api` | основний API |
| `/img/` | `demo-img` | перетворення зображення в ASCII-art |
| `/ascii/` | `demo-ascii` | ASCII-обробка |
| — | `demo-data`, `db` (MySQL), `cache` (Redis), `demo-nats` | зберігання даних, кеш, черга повідомлень |

## Налаштування ArgoCD Application

Застосунок створено через UI ArgoCD (**+ NEW APP**) з такими параметрами:

| Параметр | Значення |
|---|---|
| Application Name | `demo` |
| Project | `default` |
| Repository URL | `https://github.com/ArtemKuliniak/go-demo-app` |
| Revision | `HEAD` |
| Path | `helm` |
| Cluster | `https://kubernetes.default.svc` |
| Namespace | `demo` |
| Sync Policy | **Automatic** |
| Sync Options | `CreateNamespace=true` |

Еквівалентний декларативний маніфест:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: demo
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ArtemKuliniak/go-demo-app
    targetRevision: HEAD
    path: helm
  destination:
    server: https://kubernetes.default.svc
    namespace: demo
  syncPolicy:
    automated: {}
    syncOptions:
      - CreateNamespace=true
```

Для пришвидшення демо інтервал опитування Git зменшено з 3 хвилин до 10 секунд:

```bash
kubectl -n argocd patch configmap argocd-cm --type merge \
  -p '{"data":{"timeout.reconciliation":"10s","timeout.reconciliation.jitter":"0s"}}'
kubectl -n argocd rollout restart statefulset argocd-application-controller
```

> У продакшні замість частого опитування варто налаштувати webhook з GitHub в ArgoCD.

## Демо 1: робота застосунку

Застосунок розгорнуто ArgoCD, усі мікросервіси відповідають через Ambassador, зображення перетворюється в ASCII-art:

![MVP app demo](mvp-app.gif)

Команди демо:
```bash
# доступ до застосунку
kubectl -n demo port-forward svc/ambassador 8081:80

# поди застосунку
kubectl get pods -n demo

# кожен мікросервіс відповідає через API-шлюз
curl -s localhost:8081/api/; echo
curl -s localhost:8081/img/; echo
curl -s localhost:8081/ascii/; echo

# головна функція AsciiArtify: зображення → ASCII-art
wget -qO /tmp/g.png https://www.google.com/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png
curl -s -F 'image=@/tmp/g.png' localhost:8081/img/ | sed 's/\x1b\[[0-9;]*m//g'
```

## Демо 2: автоматична синхронізація

Повний GitOps-цикл: зміна в Git → `git push` → ArgoCD сам виявляє зміну та синхронізує кластер.
Жодних ручних дій в ArgoCD чи `kubectl apply`.

У демо змінюється кількість реплік сервісу `img` у `helm/values.yaml`:

```bash
cd go-demo-app
nano helm/values.yaml          # img.replicas: 3 → 2
git commit -am "Scale img to 2 replicas"
git push origin main
```

ArgoCD виявляє новий коміт, застосунок переходить у стан **OutOfSync**, автоматично синхронізується та повертається в **Synced / Healthy**,
а кількість подів `demo-img` у кластері змінюється відповідно до Git:

![ArgoCD auto-sync demo](mvp-autosync.gif)

## Результат

- Створено fork репозиторію продукту та ArgoCD Application, що відстежує його гілку `main`.
- Налаштовано автоматичну синхронізацію: зміни з Git розгортаються в кластері без ручного втручання.
- Застосунок працює: мікросервіси доступні через Ambassador, зображення перетворюються в ASCII-art.

## Відомі обмеження та наступні кроки

- У поточній збірці застосунку (`build-599e1af`) POST-запит з текстом на `/ascii/` призводить до падіння поду (nil pointer у HTTP-обробнику).
  Kubernetes автоматично перезапускає под, але це баг застосунку, який варто передати розробникам.
- Увімкнути в Sync Policy **Prune Resources** та **Self Heal**, щоб ArgoCD видаляв ресурси, прибрані з Git, і відкочував ручні зміни в кластері.
- Налаштувати GitHub webhook замість опитування репозиторію.
- Налаштувати CI (GitHub Actions) для збирання образу та оновлення `image.tag` у `values.yaml`, щоб замкнути повний цикл CI/CD.
