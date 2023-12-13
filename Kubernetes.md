1. How to access postgres running on a pod with kubectl?

        kubectl exec -it podname -- env PGPASSWORD=yourpgpassword psql -h yourpghostname -U yourpgusername yourpgdb
1. Copy file from a pod to your local

        kubectl cp podname:yourfile.txt yourfile.txt