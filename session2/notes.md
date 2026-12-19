
<svc-name>.<namespace>.svc.cluster.local
mongodb-svc.database.svc.cluster.local

mongodb://mongodb-svc.database.svc.cluster.local:27017/travelmemory

/etc/resolv.conf

kubectl apply -f be-secret.yml
kubectl rollout restart deployment/backend-deployment -n backend
kubectl port-forward -n backend svc/backend-svc 3001:3001

# eks

eksctl create cluster --name prashant-eks-demo-b18a --region ap-south-1 --nodegroup-name worker-nodes --version 1.37 --node-ami-family AmazonLinux2023 --node-type t3.small --nodes 2 --nodes-min 1 --nodes-max 4 --managed

eksctl create nodegroup --cluster prashant-eks-demo-b18a --region ap-south-1 --name worker-nodes --node-ami-family AmazonLinux2023 --node-type t3.small --nodes 2 --nodes-min 1 --nodes-max 4 --managed

eksctl utils write-kubeconfig --cluster prashant-eks-demo-b18a --region ap-south-1
 OR
aws eks update-kubeconfig --name prashant-eks-demo-b18a --region ap-south-1

eksctl delete nodegroup --cluster prashant-eks-demo-b18a --name worker-nodes --region ap-south-1

