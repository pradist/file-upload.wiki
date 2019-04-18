Welcome to the file-upload wiki!

kubectl create -f kube-dashboard-access.yaml
kubectl create -f kubernetes-dashboard.yaml
kubectl expose deployment file-upload --type=LoadBalancer --name=file-upload-service
kubectl proxy
http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep admin-user | awk '{print $1}')