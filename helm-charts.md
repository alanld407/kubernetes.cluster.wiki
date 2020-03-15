brew install helm
brew upgrade helm

helm repo add stable https://kubernetes-charts.storage.googleapis.com
helm search repo stable

`> `
`> helm install stable/airflow --version 6.5.0`
`> Error: must either provide a name or specify --generate-name`
`> [Alans-MacBook-Pro:~] aland% helm install stable/airflow --version 6.5.0 --generate-name`
`> NAME: airflow-1584299881`
`> LAST DEPLOYED: Sun Mar 15 12:18:03 2020`
`> NAMESPACE: default`
`> STATUS: deployed`
`> REVISION: 1`
`> TEST SUITE: None`
`> NOTES:`
`> Congratulations. You have just deployed Apache Airflow`
`>    export POD_NAME=$(kubectl get pods --namespace default -l "component=web,app=airflow" -o jsonpath="{.items[0].metadata.name}")`
`>    echo http://127.0.0.1:8080`
`>    kubectl port-forward --namespace default $POD_NAME 8080:8080`

`> 2. Open Airflow in your web browser`
`> `