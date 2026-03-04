## para instalar minikube en windows, se puede usar chocolatey:

con el comando choco install minikube
Luego, para iniciar minikube, se puede usar el comando:
minikube start
Esto iniciará un clúster de Kubernetes local en tu máquina. Puedes verificar que el clúster esté funcionando correctamente con el comando:
kubectl get nodes
Esto debería mostrarte una lista de los nodos en tu clúster, confirmando que minikube se ha instalado y está funcionando correctamente.

## para desplegar el servicio de postgres, se pueden usar los siguientes comandos:
kubectl apply -f postgres-secrets.yml
kubectl apply -f postgres-deployment.yml
kubectl apply -f postgres-service.yml

esto levanta el servicio de postgres en el clúster de Kubernetes, utilizando los secretos definidos en el archivo postgres-secrets.yml para configurar las credenciales de la base de datos. Luego, puedes verificar que el despliegue y el servicio estén funcionando correctamente con los siguientes comandos:
kubectl get deployments
kubectl get services

## ver los logs del pod de postgres:
kubectl logs <nombre-del-pod-de-postgres>
Esto te permitirá ver los logs del pod de postgres para verificar que se esté ejecutando correctamente y no haya errores. Puedes obtener el nombre del pod de postgres con el comando:
kubectl get pods

# el servicio de pgadmin se puede desplegar con los siguientes comandos:
kubectl apply -f pgadmin-secrets.yml
kubectl apply -f pgadmin.yml
Esta configuracion levantara 1 pod porque le indique replicas: 1, y el servicio de pgadmin se expondrá en el puerto 80 del nodo, lo que te permitirá acceder a la interfaz web de pgadmin desde tu navegador utilizando la dirección IP del nodo y el puerto 80.

# comandos utilizados para todas las pruebas:

minikube start
minikube stop
minikube delete
minikube service list
minikube service pgadmin-service

kubectl apply -f postgres-secrets.yml
kubectl apply -f postgres-config.yml
kubectl apply -f postgres.yml
kubectl apply -f pgadmin-secrets.yml
kubectl apply -f pgadmin.yml

kubectl get all
kubectl get pods

kubectl logs <nombre-del-pod-de-postgres>
kubectl logs <nombre-del-pod-de-pgadmin>
kubectl describe pod <nombre-del-pod-de-postgres>
kubectl describe pod <nombre-del-pod-de-pgadmin>
