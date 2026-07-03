# 💰 Cloud Cost Optimizer

Lambda-driven FinOps automation identifying zombie EC2 instances, EBS rightsizing, Spot adoption, and tagging enforcement. Delivered 28K/month savings at Cloudthread and 18% compute reduction at Uber.

## Features
- Zombie EC2 detection (CPU under 5% for 14 days)
- EBS volume rightsizing recommendations
- Spot Instance fallback automation
- Cost allocation tag enforcement via Lambda + EventBridge
- Weekly savings digest via Slack + SES

## Impact
| Organization | Savings |
|---|---|
| Cloudthread Inc. | 28K per month (22%) |
| Uber Technologies | 18% compute reduction |
| Reliance Digital | 19% monthly reduction |

## Stack
Python, Boto3, AWS Lambda, EventBridge, Cost Explorer, Terraform

---
*[Sravani Gokula](https://sravanigokula.github.io) — Platform Engineer*
