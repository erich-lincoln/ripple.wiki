## Purpose
The purpose of this page is to outline a reference architecture leveraging Ripple to conduct payment processing in a large financial institutional setting. 

A solution may consist of domestic or internation payment processing. This document describes focuses primarily on the international scenario.

## System Diagram
This diagram highlights the traffic flow of the solution as it "hops" between each of the components in the system. Combine with the Data Flow diagram to document the detailed interactions in both the logical and physical way.

![Traditional Block diagram of payment flow](http://www.officeinappropriate.com/images/ripple-systemdiagram1.jpg) 

![With Ripple diagram of payment flow](http://www.officeinappropriate.com/images/ripple-systemdiagram2.jpg) 

* RT Internal US Bank flows
* RT Interface to Ripple
* RT Interface to FX provider
* RT Internal UK Bank flows
* Scheduled settlement with Central Banks

## System Data Flow Diagram
This diagram highlights the logical flow of the information to show the high level view of how and what data moves through the solution.
 <insert diagram here>
* Data transmitted in Internal US Bank flows
* Data transmitted in Interface to Ripple
* Data transmitted in Interface to FX provider
* Data transmitted in Internal UK Bank flows
* Data transmitted in Scheduled settlement with Central Banks

* Data stored (and accessible) from US Bank
* Data stored (and accessible) from Ripple
* Data stored (and accessible) from FX provider
* Data stored (and accessible) from UK Bank
* Data stored (and accessible) from Central Banks

## Validation/Test Cases

* Person to Person - International transfer

Given: 

*  a customer with an account at a major US bank wants to "pay" someone at a major UK bank

When: 

*  both financial institutions leverage the Ripple protocol 

Then: 
*  the transaction will occur in near real-time
*  the transaction will not flow through a central counterparty
*  the transaction will use the liquidity partner offering the lowest exchange fees at the time of transaction
*  the transaction will be settled using the liquidity partner with the best FX rate at the time of transaction
*  each financial institution will has transparency into the settlement flow
*  the settlement between the central banks may occur via Ripple or via RTGS system

Given: 

*  a currency settlement happens between a major US bank and a major UK bank

When: 

*  both financial institutions **DO NOT** leverage Ripple

Then: 

*  the US and/or UK bank must maintain existing nostro/vostro accounts in the US/UK with sufficient funds for the transfers

*  a counter-party will be used to settle the transaction

*  there will be entries in ledger systems for the US Bank similar to

`(Internal) FX GBP trading account	##,###,### DR	GBP Account of counterparty     	##,###,### CR`

`USD Nostro acct for UK bank USD       	##,###,### DR	(Internal) FX USD trading account	##,###,### CR`

*  there will be entries in ledger systems for the UK Bank similar to

`USD Account of counterparty	##,###,### DR	USD Account in name of UK Bank (US vostro)	2,000,000 CR`

Given: 

*  a currency settlement happens between a major US bank and a major UK bank

When: 

*  both financial institutions **DO** leverage Ripple

Then: 

*  the neither bank maintains nostro/vostro accounts in all target currencies to fund transfers

*  each bank has a single account with a liquidity partner to to create FX offers for the bank 

*  the Ripple path-finding API returns the best FX rate for the transaction

*  there will be entries in ledger systems for the US Bank similar to

`US Bank Account with liquidity partner	##,###,### DR	LP Account for US Bank     	**##,###,### CR**`

*  there will be entries in ledger systems for the UK Bank similar to

`LP Account for UK bank         	**##,###,### DR**	UK Bank Account with LP 	##,###,### CR`



Given: 

*  a US bank offers international payment capabilities to it's customers

When: 

*  the US bank leverages Ripple's distributed ledger

Then: 

*  the banks existing processes for audit/reconsiliation can be followed

*  the banks maintain a single reserve 

*  the banks can clear, net, and settle transactions 24/7/365


### My Unresolved Use Cases
Given: 

 a financial institution leverages Ripple technology 

 and the risk/audit team has not autorized data storage of premises location

When: 

Then: 

Given: 

 a financial institution leverages Ripple technology 

 and the risk/audit team has not autorized publication of distributed ledger data  

When: 

Then: 

### Diagrams for Logical or Actual Physical Infrastructure Representations (if known)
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

