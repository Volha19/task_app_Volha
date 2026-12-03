Конечно. Вот последовательность для PowerShell, чтобы восстановить `demo-web` после удаления Pod или namespace. Выполняй команды по одной.

### 1. Проверить кластер и контекст

```powershell
kind get clusters
```

В списке должен быть `demo`. Если его нет, создай кластер:

```powershell
kind create cluster --name demo
```

Выбери контекст и проверь подключение:

```powershell
kubectl config use-context kind-demo
kubectl config current-context
kubectl cluster-info
```

`current-context` должен показать `kind-demo`, а `cluster-info` — адрес Kubernetes API.

### 2. Создать namespace, если его удалили, и применить Pod

Эта команда создаст `demo-test`, если его нет, или оставит как есть, если он уже существует:

```powershell
kubectl create namespace demo-test --dry-run=client -o yaml | kubectl apply -f -
```

Затем примени `demo-web.yaml`:

```powershell
kubectl apply -f kubernetes/demo-web.yaml
```

### 3. Проверить готовность

```powershell
kubectl get pods -n demo-test
kubectl wait --for=condition=Ready pod/demo-web -n demo-test --timeout=120s
```

Готовый Pod должен показывать `1/1` и `Running`.

Если он не станет готовым:

```powershell
kubectl describe pod demo-web -n demo-test
```

### 4. Открыть приложение

Порт `8080` у тебя уже был занят, поэтому используй `8081`:

```powershell
kubectl port-forward -n demo-test pod/demo-web 8081:80
```

Оставь эту команду выполняться и открой http://localhost:8081. Остановить port-forward можно сочетанием `Ctrl+C`.


  kubectl create secret generic demo-token --from-lite
ral=GREETING_KEY=demovalue
secret/demo-token created