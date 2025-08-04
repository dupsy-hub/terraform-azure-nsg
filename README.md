# Terraform Azure Network Security Group (NSG) Module
This module creates Azure Network Security Groups (NSGs) for common application tiers: web, application, and database. It allows you to define custom inbound security rules for each NSG.

Usage
To use this module, include it in your Terraform configuration and provide the required variables, including the ingress rules for each tier.

## How to reference them in your module

Output ids

> module.nsg.nsg_ids["web"]


Output Names

> module.nsg.nsg_names["data"]

