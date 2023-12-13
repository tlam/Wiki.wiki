1. How to access postgres running on a pod with kubectl?

        kubectl exec -it podname -- env PGPASSWORD=yourpgpassword psql -h yourpghostname -U yourpgusername yourpgdb