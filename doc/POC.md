# PoC: GitOps-система ArgoCD для «AsciiArtify»

## Мета

Перевірити технічну можливість розгортання GitOps-системи **ArgoCD** на локальному Kubernetes-кластері **k3d**,
обраному на етапі [Concept](Concept.md), та налаштувати доступ команди до графічного інтерфейсу ArgoCD.

| Компонент | Версія |
|---|---|
| k3d (k3s) | Kubernetes v1.35.5+k3s1, 2 вузли (server + agent) |
| ArgoCD | v3.6.4 |

## Демо

Розгортання кластера, встановлення ArgoCD та отримання доступу:

![ArgoCD install](argocd.gif)

Вхід у графічний інтерфейс ArgoCD:

![ArgoCD UI](ArgoUI.gif)

Запис терміналу: [argocd.cast](argocd.cast) — відтворити локально: `asciinema play doc/argocd.cast`

## Інструкція: отримання доступу до інтерфейсу ArgoCD

### Передумови
- Docker Engine (або Rancher Desktop)
- [k3d](https://k3d.io/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

### 1. Створити кластер Kubernetes
```bash
k3d cluster create argo --agents 1
kubectl get nodes
```

### 2. Встановити ArgoCD
```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
> `--server-side` потрібен, бо CRD ArgoCD завеликі для звичайного `kubectl apply`.

Дочекатися готовності всіх компонентів:
```bash
kubectl wait --for=condition=available deployment --all -n argocd --timeout=300s
kubectl rollout status statefulset argocd-application-controller -n argocd
kubectl get pods -n argocd
```

### 3. Отримати початковий пароль адміністратора
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

### 4. Відкрити доступ до інтерфейсу
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### 5. Увійти в UI
1. Відкрити у браузері **https://localhost:8080**
2. Підтвердити виключення для самопідписаного сертифіката (Advanced → Proceed)
3. Логін: `admin`, пароль — з кроку 3

Після входу відкривається сторінка **Applications**. У **Settings → Clusters** видно кластер `in-cluster`
(`https://kubernetes.default.svc`): ArgoCD керує кластером, у якому встановлений.

### Безпека
- Після першого входу змініть пароль: **User Info → Update Password**,
  потім видаліть початковий секрет: `kubectl -n argocd delete secret argocd-initial-admin-secret`
- `port-forward` підходить для локального PoC. Для спільного доступу команди на наступних етапах — Ingress (Traefik у k3s) з TLS та SSO.

### Видалення
```bash
k3d cluster delete argo
```

## Результат

- Кластер k3d розгорнуто однією командою за ~20 с.
- ArgoCD встановлено з офіційних маніфестів, усі компоненти в стані `Running`.
- Доступ до графічного інтерфейсу налаштовано та перевірено.

Система ArgoCD готова до реалізації **MVP**: підключення Git-репозиторію AsciiArtify та створення
першого Application для автоматичного розгортання застосунку.
