# RDS Postgres DB
- select aurora postgres
- select our VPC
- when db is created, look at "writer" under the cluster
  - grab port and endpoint
  - in security group, select inbound and set the IPv4 CIDR (10.0.0.0/16 for example) you find on your VPC
  - this opens up your port so that ECS can access it

#ECR Repo
- using this github repo, create a ECR repo and then use the deploy commands (currently in deploy.sh) to push up an image
- grab the image URI for our task definition container

# ECS Task Definition
- create task 
- connect our ECR image to our task
  - add our env vars under the container slide out

# ECS Cluster
- create a cluster
- inside of the cluster, go to tasks and create a fargate task
  - select the definition we created above
  - edit the security group, custom tcp opening up the 4466 port that prisma runs on

# deploy 
- run prisma deploy pointing to the public ip on our task with ie http://PUBLIC_IP:4466/dev 