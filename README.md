# MLOps Infrastructure with ArgoCD and MLflow

Цей репозиторій містить повну MLOps інфраструктуру, розгорнуту на AWS EKS з використанням Terraform та GitOps підходу через ArgoCD.

## 🏗️ Архітектура

- **Kubernetes кластер**: Minikube (локальний розробницький кластер)
- **ArgoCD**: GitOps контролер для автоматичного розгортання додатків
- **MLflow**: Платформа для управління ML експериментами та моделями
- **Terraform**: Infrastructure as Code для управління інфраструктурою
- **Docker**: Контейнеризація додатків

## 📸 Скріншоти робочої системи

### ArgoCD Dashboard
![ArgoCD Dashboard](images/argocd.png)

### MLflow UI
![MLflow UI](images/mlflow.png)

## 📁 Структура проекту

```
├── argocd/                     # Terraform конфігурація для ArgoCD (AWS EKS)
│   ├── main.tf                 # Основна конфігурація Helm релізу ArgoCD
│   ├── variables.tf            # Змінні для Terraform
│   ├── outputs.tf              # Вихідні значення
│   ├── terraform.tf            # Конфігурація провайдерів
│   ├── backend.tf              # S3 backend для Terraform state
│   └── values/
│       └── argocd-values.yaml  # Helm values для ArgoCD
├── argocd-local/               # Terraform конфігурація для локального ArgoCD
│   ├── main.tf                 # Локальна конфігурація для Minikube
│   ├── variables.tf            # Змінні для локального розгортання
│   └── outputs.tf              # Вихідні значення
├── applications/
│   ├── application.yaml        # ArgoCD Application з MLflow ресурсами (AWS)
│   ├── mlflow-local.yaml       # MLflow ресурси з ArgoCD Application (для GitOps)
│   └── mlflow-standalone.yaml  # MLflow ресурси без ArgoCD (для локального тестування)
└── eks/                        # EKS кластер конфігурація (опціонально)
    ├── main.tf                 # Конфігурація EKS кластера
    ├── variables.tf            # Змінні для EKS
    └── terraform.tf            # Провайдери для EKS
```

## 🚀 Розгортання

### 1. Підготовка локального кластера

```bash
# Запуск Docker Desktop (якщо не запущений)
open -a Docker

# Запуск minikube
minikube start
```

### 2. Розгортання ArgoCD через Terraform (Локальна версія)

```bash
cd argocd-local
terraform init
terraform plan
terraform apply
```

### 2. Отримання паролю ArgoCD

```bash
kubectl get secret argocd-initial-admin-secret -n infra-tools -o jsonpath="{.data.password}" | base64 --decode && echo
```

**Пароль для поточної сесії**: `yCZ7tPWdcvubqYj2`

### 3. Доступ до ArgoCD UI

```bash
kubectl port-forward svc/argocd-server -n infra-tools 8080:80
```

ArgoCD UI: http://localhost:8080

- Логін: `admin`
- Пароль: отриманий на кроці 2

### 4. Розгортання MLflow 

```bash
# Розгортання MLflow компонентів (standalone версія без GitOps)
kubectl apply -f applications/mlflow-standalone.yaml

# Перевірка статусу
kubectl get all -n mlflow

# Очікування готовності
kubectl wait --for=condition=ready pod -l app=mlflow -n mlflow --timeout=120s
```

**Примітка**: Для локального тестування використовуємо прямий kubectl замість GitOps, оскільки репозиторій ще не створений на GitLab.

### 5. Доступ до MLflow UI

**Для Minikube використовуйте:**
```bash
minikube service mlflow-service -n mlflow
```

Ця команда автоматично відкриє MLflow UI в браузері або покаже URL (наприклад: http://127.0.0.1:59571)

**Альтернативно (для EKS/інших кластерів):**
```bash
kubectl port-forward -n mlflow svc/mlflow-service 5000:5000
```
MLflow UI: http://localhost:5000

## 📊 Конфігурація ресурсів

### ArgoCD

- Оптимізовано для нод типу `t3.small`
- Зменшено ресурси для компонентів (server, repo-server, application-set-controller)
- Використовується LoadBalancer сервіс

### MLflow

- **Образ**: `ghcr.io/mlflow/mlflow:v2.8.1`
- **База даних**: SQLite (`/tmp/mlflow.db`)
- **Артефакти**: локальне сховище (`/tmp/artifacts`)
- **Ресурси**:
  - Requests: 256Mi RAM, 100m CPU
  - Limits: 512Mi RAM, 300m CPU

## 🔧 Налаштування GitOps

ArgoCD Application моніторить:

- **Репозиторій**: https://gitlab.com/renerroll/mlops.git
- **Гілка**: `lesson-7`
- **Шлях**: `applications/`
- **Автосинхронізація**: включена з `prune` та `selfHeal`

## 📝 Основні команди

### Моніторинг стану

```bash
# Перевірка статусу ArgoCD додатків
kubectl get applications -n infra-tools

# Перевірка статусу MLflow
kubectl get all -n mlflow

# Перегляд логів MLflow
kubectl logs -n mlflow deployment/mlflow-server --tail=50

# Загальний статус кластера
kubectl get nodes
kubectl get pods --all-namespaces
```

### Керування додатками

```bash
# Примусова синхронізація ArgoCD
kubectl annotate app mlflow-app -n infra-tools argocd.argoproj.io/refresh=hard --overwrite

# Перезапуск MLflow deployment
kubectl rollout restart deployment/mlflow-server -n mlflow

# Масштабування MLflow
kubectl scale deployment/mlflow-server -n mlflow --replicas=2
```

### Доступ до UI

```bash
# ArgoCD UI (в окремому терміналі)
kubectl port-forward svc/argocd-server -n infra-tools 8080:80
# Відкрити: http://localhost:8080
# Логін: admin, Пароль: yCZ7tPWdcvubqYj2

# MLflow UI (для Minikube)
minikube service mlflow-service -n mlflow
# Автоматично відкриється в браузері або покаже URL

# MLflow UI (альтернативно, для інших кластерів)
kubectl port-forward -n mlflow svc/mlflow-service 5000:5000
# Відкрити: http://localhost:5000
```

## ✅ Поточний статус розгортання

- ✅ **Docker Desktop**: Запущений і працює
- ✅ **Minikube**: Kubernetes кластер активний
- ✅ **ArgoCD**: Розгорнуто та працює в namespace `infra-tools`
- ✅ **MLflow**: Розгорнуто як standalone (без GitOps) в namespace `mlflow`
- ✅ **Port-forwards**: Налаштовано для обох сервісів
- ⚠️  **GitOps**: Тимчасово відключено (репозиторій не створений)

## 🌐 Доступні ендпоінти

- **ArgoCD UI**: http://localhost:8080 (admin/yCZ7tPWdcvubqYj2)
- **MLflow UI**: Використовуйте `minikube service mlflow-service -n mlflow` (автоматичний URL)

### 🏷️ Версії

- **ArgoCD**: v2.8.4
- **MLflow**: v2.8.1
- **Terraform**: >= 1.0
- **Kubernetes**: 1.27+

## � **Особливості роботи з Minikube**

**Доступ до сервісів:**
- Для сервісів типу `ClusterIP` в Minikube потрібно використовувати `minikube service`
- `kubectl port-forward` може не працювати через особливості Docker Desktop networking
- Minikube автоматично створює tunnel і надає зовнішній URL

**Команди для доступу:**
```bash
# Отримати URL для MLflow
minikube service mlflow-service -n mlflow --url

# Відкрити MLflow в браузері
minikube service mlflow-service -n mlflow

# Перелік всіх доступних сервісів
minikube service list
```

### Для production використання:

Щоб перейти на production AWS EKS:
1. Створіть EKS кластер: `cd eks && terraform apply`
2. Використайте оригінальну конфігурацію: `cd argocd && terraform apply`
3. Налаштуйте GitOps з вашим GitLab репозиторієм

### Щоб увімкнути GitOps (після створення репозиторію):

1. **Створіть репозиторій на GitLab**: `https://gitlab.com/renerroll/mlops.git`
2. **Завантажте код в репозиторій**:
   ```bash
   git init
   git add .
   git commit -m "Initial MLOps infrastructure"
   git remote add origin https://gitlab.com/renerroll/mlops.git
   git push -u origin main
   ```
3. **Оновіть ArgoCD Application** з правильним URL репозиторію
4. **Створіть ArgoCD Application**:
   ```bash
   kubectl apply -f applications/mlflow-local.yaml
   ```
5. **Видаліть standalone версію**:
   ```bash
   kubectl delete -f applications/mlflow-standalone.yaml
   ```

**🎯 Ваша MLOps інфраструктура готова до використання!**
