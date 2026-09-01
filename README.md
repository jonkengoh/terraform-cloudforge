# Terraform Cloud Engineering Project

## Overview

This project is a hands-on cloud engineering learning project designed to build practical experience with cloud infrastructure, networking, security, Infrastructure as Code, and troubleshooting.

The infrastructure will be provisioned using Terraform and will be developed incrementally so that each component can be understood, tested, documented, and reproduced independently.

The project is also intended to serve as a technical portfolio project demonstrating practical understanding of cloud infrastructure and Infrastructure as Code.

## Objectives

The primary objectives of this project are to:

* Learn Terraform and declarative Infrastructure as Code.
* Build a practical understanding of cloud networking.
* Understand virtual networks, subnets, routing, and internet connectivity.
* Implement public and private network segmentation.
* Configure cloud security controls such as security groups and IAM.
* Deploy a Linux-based application workload.
* Understand load balancing and high availability.
* Explore private backend resources and database connectivity.
* Implement basic monitoring and reliability practices.
* Practice systematic cloud infrastructure troubleshooting.
* Document architectural and engineering decisions.
* Develop a reproducible infrastructure deployment that can be created and destroyed using Terraform.

## Planned Architecture

The initial target architecture is:

```
Internet
   │
   ▼
Application Load Balancer
   │
   ├──────────────┐
   ▼              ▼
Application    Application
Instance #1    Instance #2
   │              │
   └──────┬───────┘
          ▼
   Private Backend
```

The final architecture will be refined during development based on:

* Cost
* Security
* Learning value
* Complexity
* Availability requirements
* Reproducibility

The architecture diagram will be updated as the infrastructure develops.

## Technologies

Planned technologies include:

* AWS
* Terraform
* Linux
* Git / GitHub
* Docker
* CI/CD
* Cloud monitoring

Additional AWS services will only be introduced where they provide meaningful learning or architectural value.

## Learning Focus

The project prioritises the following areas:

1. Terraform fundamentals
2. Cloud networking
3. Network security
4. Linux compute
5. Load balancing
6. High availability
7. Monitoring and reliability
8. Troubleshooting
9. Docker and CI/CD

The project intentionally avoids unnecessary architectural complexity. The goal is to understand the infrastructure rather than deploy a large number of services without understanding their purpose.

## Cost Considerations

This is a learning project, so cost control is a major consideration.

Potentially chargeable resources will be identified before deployment. Resources will be destroyed when they are no longer required, and the project will favour low-cost alternatives where they provide comparable learning value.

No cloud credentials, secrets, private keys, or sensitive Terraform configuration will be committed to the repository.

## Project Status

Status: Planning / Terraform fundamentals

The project is currently in the planning stage. Infrastructure has not yet been provisioned.

## Documentation

Project documentation will be developed alongside the infrastructure and will cover topics including:

* Architecture
* Networking
* Security
* Terraform workflow
* Troubleshooting
* Cost considerations
* Lessons learned
* Future improvements

## Future Improvements

Potential future improvements include:

* HTTPS/TLS
* Web Application Firewall
* Managed database
* Containerised application deployment
* Container registry
* CI/CD pipeline
* Automated testing
* Monitoring and alerting
* Improved disaster recovery
* Infrastructure testing