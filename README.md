# azure-pipeline-cd

This is a yaml template for Azure DevOps pipelines that builds a python project using poetry.  It includes python linting, unit testing, sonarqube, IaC validation and deployment using Terraform.

It is modular with the stages and steps to minimize code duplication and to increase extensibility.

It is made for trunk based development using the parameters for long-lived stable environments and short-lived feature environments for testing.
