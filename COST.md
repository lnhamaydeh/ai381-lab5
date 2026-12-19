# COST.md · the churn service on AKS vs Azure Container Apps

Pay-as-you-go, Linux, East US, USD, 730 h/month (Azure Pricing Calculator, December 2026).

## AKS (same setup as minikube)
| Item | Choice | Per month |
|---|---|---|
| Cluster management | AKS Free tier | $0 |
| Nodes | 2 x Standard_D2s_v5 (2 vCPU, 8 GiB), ~$0.096/h | ~$140 |
| OS disks | 2 managed disks | ~$20 |
| Load balancer | Standard LB for the Gateway | ~$18 |
| Public IP | 1 static IP | ~$4 |
| Monitoring | Prometheus + Grafana inside the cluster | $0 extra |
| **Total** | | **~ $182** |

## Azure Container Apps, scaled to zero
| Usage | Per month |
|---|---|
| Class use (~2 h/day, 0.5 vCPU / 1 GiB): inside the free grant (180,000 vCPU-s, 360,000 GiB-s, 2 M requests) | ~ $0 |
| Always on, 1 replica 24/7 | ~ $35 |

## When each wins
Container Apps wins for one small model API with low or spiky traffic: it scales to zero and we run no cluster.
AKS wins when we run many services or need our own autoscaling, Gateway, GitOps and in-cluster monitoring, with steady traffic that keeps the nodes busy.
For this churn API alone, Container Apps is about 5x cheaper; AKS pays off only when we need the extra control.
