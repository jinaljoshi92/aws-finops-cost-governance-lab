# aws-finops-cost-governance-lab
AWS Cost Governance Lab: FinOps in Practice

Author: Jinal Joshi | LinkedIn: https://www.linkedin.com/in/jinalhjoshi | Mumbai, India

Region: Asia Pacific (Mumbai) | Lab period: 8–11 December 2026 (all resources deleted afterwards)

A hands-on FinOps project on AWS. I set up cost visibility and guardrails, built a small tagged sandbox to generate real billing data, analyzed where the money went, and modeled savings options (Savings Plans, Spot, scheduling, Graviton, storage tiering).

Scope note: This is a learning lab, not production work. I created a small sandbox only so there would be real billing data to analyze. Savings figures below are estimates from the AWS Pricing Calculator, not realized savings.

Why this project

Companies overspend on cloud when nobody can see who is spending what. FinOps closes that gap. I wanted to show I can do the core analyst workflow end to end: set up visibility, allocate cost, find waste, and recommend savings with numbers.

What I did
Area	What I set up	Why it matters
Access security	IAM admin user for daily work, MFA on root	Root is never used for routine tasks
Budgets	$1 monthly cost budget with an 80% actual-cost alert	Early warning before spend gets out of hand
Anomaly detection	Cost Anomaly Detection monitor (AWS services) with a daily email summary	Catches unexpected spikes per service
Cost allocation	Tags Project, Owner, Environment activated as cost allocation tags	Lets cost be split by project and environment
Sandbox	1 small EC2 instance (t3.micro), 1 unattached 1 GiB EBS volume, 1 S3 bucket, all tagged	Real data to analyze, plus a deliberate "waste" example
Analysis	AWS Cost Explorer by service, by day, and by tag	Where the money went
Savings modeling	AWS Pricing Calculator: On-Demand vs Savings Plans vs Spot, off-hours, Graviton	Commitment and rightsizing recommendations
Storage	S3 lifecycle rule: Standard-IA after 30 days, Glacier Instant Retrieval after 90 days	Storage tiering
Cleanup	All resources deleted after analysis	Cost discipline

In a real company, engineers create and run resources while FinOps analysts own visibility, allocation, analysis and recommendations. Here I played both roles: engineer only to build the sandbox, analyst for everything else.

Findings (Cost Explorer, December 2026)

Total spend for the period was $0.76.

Service	Cost	Share
EC2 instances	$0.58	~76%
Tax	$0.12	~16%
EC2-Other (likely EBS storage)	$0.06	~8%
S3, Glue, KMS	$0.00	0%
Compute was the main cost driver. EC2 instance hours made up about three quarters of spend, even for a single small instance. This matches what happens at scale.
The instance looked idle. CloudWatch showed average CPU of about 0.15–0.19% over the ~3-hour window I captured, so it appeared heavily oversized for its workload. It is a candidate to shut down, schedule or downsize.
Tagging was inconsistent, and it split the data. The Project tag report showed one project spread across separate lines: finops-lab-ec2 ($0.44), finops-lab ($0.00) and untagged ($0.31, about 41% of spend). The instance appears to have carried a different Project value than the other resources, and a single inconsistent value is enough to split one project's cost into two lines. Cost allocation tags are also not retroactive, so spend before activation could not be assigned to any project. Part of the untagged amount is tax. This is why companies enforce tag standards.
Orphaned storage exists even in a tiny account. An unattached 1 GiB EBS volume stayed in "Available" state while still billing. At company scale, forgotten volumes become a regular source of waste.
S3 lifecycle rules don't help tiny files. The default minimum object size for transitions is 128 KB, and my 119.9 KB test file was below it. Lifecycle rules pay off for large, older data.
Savings modeling (AWS Pricing Calculator, Mumbai, Linux, t3.micro)

Formulas used:

Monthly cost = hourly price × 730 hours
Saving % = (On-Demand cost − option cost) ÷ On-Demand cost × 100
Annual cost for N instances = monthly cost × N × 12
Option	Monthly (1 instance)	Saving	Annual (20 instances)
On-Demand	$8.18	–	~$1,963
Compute Savings Plan (1 yr, no upfront)	$3.94	~52%	~$946
EC2 Instance Savings Plan (1 yr, no upfront)	$3.43	~58%	~$823
Spot (assuming the 68% historical average discount)	~$2.62	~68%	~$629

Spot prices vary, so the Spot row depends on the assumed discount.

Other scenarios

Off-hours scheduling: running a dev instance 12 hours a day on weekdays (about 264 hours a month) costs about $2.96 vs $8.18, roughly 64% lower.
Graviton (Arm): t4g.micro is $0.0056/hour vs $0.0112 for t3.micro with the same 2 vCPU and 1 GiB memory, a 50% lower hourly price. Workloads must be compatible with Arm, so I would test first.
S3 storage classes (illustrative, 1 TB):
Class	Monthly	Annual	Saving vs Standard
Standard	$25.00	$300	–
Standard-IA	$13.80	~$166	~45%
Glacier Instant Retrieval	$5.00	$60	~80%

IA and Glacier classes have retrieval fees and minimum storage periods, so they suit data that is rarely read.

Recommendations (what I would propose at company scale)
Enforce a tagging standard (Project, Owner, Environment) with fixed allowed values, and report untagged spend as a KPI. Target near-zero untagged cost.
Rightsize or schedule low-utilization instances. Anything near 0% CPU should be reviewed. Dev and test servers should shut down off-hours.
Cover steady workloads with Savings Plans after reviewing usage stability, and use Spot only for interruption-tolerant jobs. Avoid over-committing.
Evaluate Graviton (Arm) instances for compatible workloads.
Clean up orphaned resources on a schedule, such as unattached volumes.
Apply S3 lifecycle rules to large, rarely accessed data, accounting for retrieval fees and minimum object sizes.
Keep budgets and anomaly alerts on every account, reviewed in a regular FinOps meeting.
Tools used

AWS Billing and Cost Management (Budgets, Cost Explorer, Cost Anomaly Detection, Cost allocation tags), EC2, EBS, S3, CloudWatch, IAM, AWS Pricing Calculator.

Screenshots

Cost by service (Cost Explorer) Cost by service

Cost by Project tag Cost by Project tag

CloudWatch CPU utilization of the lab instance CPU utilization

S3 lifecycle rule S3 lifecycle rule

Unattached (orphaned) EBS volume Orphan volume

What I learned
Reading a cloud bill and tracing cost to a specific service and day
Why consistent tagging decides whether cost can be allocated at all
The trade-off between discount depth and commitment risk (On-Demand, Savings Plans, Spot)
Checking tool output by hand, with the formulas above
