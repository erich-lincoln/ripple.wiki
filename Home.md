## Purpose
The purpose of this page is to outline a reference architecture leveraging Ripple to conduct payment processing in a large financial institutional setting. 

A solution may consist of domestic or internation payment processing. This document describes focuses primarily on the international scenario.

## System Diagram
This diagram highlights the traffic flow of the solution as it "hops" between each of the components in the system. Combine with the Data Flow diagram to document the detailed interactions in both the logical and physical way.
## System Data Flow Diagram
This diagram highlights the logical flow of the information to show the high level view of how and what data moves through the solution.
### Insert Logical or Actual Physical Infrastructure Representations (if known)
* Production Environment
* Testing Environment
* Development Environment

## Application - Server Roles
### Server Type A
* Associated Applications
* Interfaces and/or Exposed Services

### Server Type B
* Associated Applications
* Interfaces and/or Exposed Services
## Network/Security Requirements
* Access Rights/Permissions

## Infrastructure - Server Roles
### Server Type A
* Associated Applications
* Required software/Dependencies
* Connectivity Requirements
* Interfaces and/or Exposed Services
### Server Type B
* Associated Applications
* Required software/Dependencies
* Connectivity Requirements
* Interfaces and/or Exposed Services
## Network/Security Requirements
* Firewall/ACL
* Load Balancing
* DNS
* LDAP

## Validation/Test Cases

* Person to Person - US Domestic payments

* Person to Person - International transfer
Given: 
 a customer with an account at a major US bank wants to "pay" someone at a major UK bank
When: 
 both financial institutions leverage the Ripple protocol 
Then: 
 the transaction will occur in near real-time
 the transaction will not flow through a central counterparty
 the transaction will use the liquidity partner offering the lowest exchange fees at the time of transaction
 the transaction will be settled using the liquidity partner with the best FX rate at the time of transaction
 each financial institution will has transparency into the settlement flow
 the settlement between the central banks may occur via Ripple or via RTGS system


* Public
* Secured

* On premise
* Cloud

## Operations and Maintenance - Server Roles
### Server Type A
* Scheduled Jobs
* Manual Jobs
* Backup/Archive Strategy
* DR Strategy
### Server Type B
* Scheduled Jobs
* Manual Jobs
* Backup/Archive Strategy
* DR Strategy

