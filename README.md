# Monolith to Microservices on AWS

Migration of a monolithic Node.js message board application
to a microservices architecture on Amazon ECS.

## Overview

This project was completed in June 2024 as part of an
AWS Academy lab.

The objective was to containerize a monolithic application,
deploy it on Amazon ECS, and migrate it to three independent
microservices: Users, Posts and Threads.

## Technologies

- AWS Cloud9
- Docker
- Amazon ECR
- Amazon ECS (EC2 launch type)
- Amazon EC2
- Application Load Balancer
- Amazon VPC
- AWS IAM
- Node.js

## Architecture

![AWS Architecture](docs/architecture.png)

The Application Load Balancer routes incoming API requests
to the corresponding ECS services based on URL paths.

| Path | Service |
|---|---|
| `/api/users*` | Users service |
| `/api/posts*` | Posts service |
| `/api/threads*` | Threads service |

## Application Decomposition

![Application Decomposition](docs/monolith-decomposition.png)

The original application grouped all API routes in a single
`server.js` file and stored its sample data in a single
`db.json` file.

The application was split into three independent microservices.
Each service has its own server code, data, dependencies
and Dockerfile.

### Application Source Structure

```text
1-no-container/
├── index.js
├── server.js
├── db.json
└── package.json

2-containerized-monolith/
├── server.js
├── db.json
├── package.json
└── Dockerfile

3-containerized-microservices/
├── users/
│   ├── server.js
│   ├── db.json
│   ├── package.json
│   └── Dockerfile
├── posts/
│   ├── server.js
│   ├── db.json
│   ├── package.json
│   └── Dockerfile
└── threads/
    ├── server.js
    ├── db.json
    ├── package.json
    └── Dockerfile
```

This structure allows each microservice to be built,
deployed and scaled independently.

## Implementation

1. Tested the original monolithic application in AWS Cloud9.
2. Built the Docker image of the monolith.
3. Pushed the container image to Amazon ECR.
4. Deployed the containerized monolith on Amazon ECS.
5. Built and pushed separate microservice images.
6. Configured ECS task definitions and services.
7. Configured ALB target groups and path-based routing.
8. Validated the API endpoints.
9. Scaled down the original monolithic service.

## Results

- Three independently deployed ECS microservices.
- Private container image repositories in Amazon ECR.
- Path-based routing through an Application Load Balancer.
- Successful automated lab validation.
- Original monolithic service scaled down to zero tasks.

## Documentation

[Detailed project report](docs/Monolith-to-Microservices-AWS.pdf)

## Source Code Attribution

The application source code was provided by AWS Academy
as part of the "Breaking a Monolithic Node.js Application
into Microservices" lab.

The source code is not redistributed in this repository.
The application structure is included for documentation purposes.

Related AWS reference implementation:
https://github.com/awslabs/amazon-ecs-nodejs-microservices

My contribution focused on containerization, AWS deployment,
load balancing, API validation and technical documentation.