## Purpose
The purpose of this page is to outline my understanding of a reference architecture that leverages Ripple to conduct payment processing in a large financial institutional setting. This document is for discussion only and may contain incorrect assumptions or assertions. 

A solution may consist of domestic or internation payment processing. This document describes focuses primarily on the international scenario.

## System Diagram
This diagram highlights the traffic flow of the solution as it "hops" between each of the components in the system. Combine with the Data Flow diagram to document the detailed interactions in both the logical and physical way.

A traditional high level system payment flow.

![Traditional Block diagram of payment flow](http://www.officeinappropriate.com/images/ripple-systemdiagram1.jpg) 

* Current transfer approaches require increasing large capital for nostro accounts in each target flat currency to avoid risk.

A high level payment flow leveraging Ripple.

![With Ripple diagram of payment flow](http://www.officeinappropriate.com/images/ripple-systemdiagram2.jpg) 

* A math-based currency like XRP allows for transactions to occur without a counter-party.

* RT Internal US Bank flows
* RT Interface to Ripple for distributed ledger
* RT Interface to Ripple Gateway for FX providers
* RT Internal UK Bank flows
* RT Interactions with Central Banks for funding (if needed)

## System Data Flow Diagram
This diagram highlights the logical flow of the information to show the high level view of how and what data moves through the solution.

![Block diagram of US to UK flow](http://www.officeinappropriate.com/images/ripple-systemdiagram3.jpg) 

Implementing ripple between two of the largest banks in the US and UK (for example) would be a straight forward technical solution and could reduce operational fees and delays significantly, if they are willing to be transparent.

![Block diagram of Chase to Llyods flow](http://www.officeinappropriate.com/images/ripple-systemdiagram4.jpg) 

The following modifications would need to be added to their existing infrastructure.

* New hosted servers with the ripple daemon.
* These servers would need FW publication rules to the peer network servers in the Ripple community
* Modifications to existing middleware and payment services to query ripple APIs for transaction and path information.
* The bank must establish a reserve of XRP for ledger creation sufficient for the target volume of transactions.
* The bank must determine which currencies they will support or if they will use XRP as a bridge currency for any authorized Market Maker.
* The bank must create an account with a Market Maker that deals in the target currencies (if not using XRP) or publish out their existing exchange as a gateway on the network.
* Modification of existing ledger and settlement processes to pull Ripple data into existing ledger activites including settlement and audit processes.
* Risk must sign off on public access to transactional ledger data being seen by all members of the Ripple community.

![Block diagram of Regulatory and Compliance Accountability](http://www.officeinappropriate.com/images/ripple-systemdiagram5.jpg) 

Reminder: Ripple provides the protocol and technology for the safe and accurate transfer of the funds, the individual banks must still provide regulatory complaince for the transactions. Rules for anti-money laundering (KYC) and government imposed restricted commerce remain the responsibility of the individual financial institutions.

### Understanding what is in the ledger and transaction details.

As data transmitted into the distributed Ripple ledger contains information for all transactions performed on the network not just transactions specific to your financial institution, this level of transparency may be a concern to incumbent banks. Full disclosure of all transactions to the entire community is seen as a risk to many companies that rely on obscurity for protection. The account and balance data contained in the ripple ledger does not comprise PII data, it is considered confidential data and therefore subject to significant risk and audit concerns that must be overcome.

`Application API JSON responses can be found at https://ripple.com/build/websocket-tool/#transaction_entry`

`Gateway Service operations are referenced at https://ripple.com/build/gatewayd/ and provide detailed information on configuration and interfaces`

Do to the near real-time distributed nature of the ledger, along with the primary attributes of any journal entry - account, balance, and timestamp additional data provides context to each transaction in the JSON response. 
* To generate consensus on a good transaction, the ledger index is passed.
* To link debits and credits across institutions, the issuer is provided (although I saw references to deprication)
* Also to link debits and credits across institutions, the previous transaction information is included to allow you to walk the tree of associated transactions.
* To ensure proper rollback, transaction results of success and failure.

_Does the system ensure rollbacks do not charge a fee to the user for a canceled transaction - regulatory reqt? Or does that fall on process and operations to ensure?_

_How does Codius provide protection for unauthorized transactions - denying transactions outside authorized ranges to protect accounts?_

_Can tokenized account information fulfill legal requirements on ledger_entry and transaction_entry?_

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

*  there will be entries in the ledger systems for the US Bank similar to

`(Internal) FX GBP trading account	### DR	GBP Account of counterparty     	### CR`

`USD Nostro acct for UK bank USD       	### DR	(Internal) FX USD trading account	### CR`

*  there will be entries in ledger systems for the UK Bank similar to

`USD Account of counterparty	### DR	USD Account in name of UK Bank (US vostro)	### CR`

*  once these transactions are respolved to the individual rippled servers, the consensus of the transaction will replicate in the ledger and be published to all the distributed nodes.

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

*  once these transactions are respolved the consensus of the transaction will replicate in the ledger and be published to all distributed nodes.



Given: 

*  a US bank offers international payment capabilities to it's customers

When: 

*  the bank leverages XRP for the bridge currency

Then: 

*  the banks send XRP from their account wihtout having to agree upon a FX provider

*  the banks do not incur a transfer fee on the network 

*  the banks can continue to use their prefered currency with disregard for target currency


Given: 

*  a US bank offers international payment capabilities to it's customers

When: 

*  the US bank leverages Ripple's distributed ledger

Then: 

*  the banks existing processes for audit/reconsiliation can be followed

*  the banks maintain a single reserve 

*  the banks can clear, net, and settle transactions 24/7/365


Given: 

*  a customer cancels a transaction

When: 

*  the banks leverage the Ripple protocol

Then: 

*  the banks send XRP from their account wihtout having to agree upon a FX provider

*  the banks do not incur a transfer fee on the network 

*  the banks can continue to use their prefered currency with disregard for target currency




### _My Unresolved Use Cases_
_Given: _

 _a financial institution leverages Ripple technology _

 _and the risk/audit team has not autorized data storage of premises location_

_When: _

_Then: _

_Given: _

 _a financial institution leverages Ripple technology _

 _and the risk/audit team has not autorized publication of distributed ledger data  _

_When: _

_Then: _

_### Diagrams for Logical or Actual Physical Infrastructure Representations (if known)_
_* Production Environment_
_* Testing Environment_
_* Development Environment_

_## Application - Server Roles_
_### Server Type A_
_* Associated Applications_
_* Interfaces and/or Exposed Services_

_### Server Type B_
_* Associated Applications_
_* Interfaces and/or Exposed Services_
_## Network/Security Requirements_
_* Access Rights/Permissions_

_## Infrastructure - Server Roles_
_### Server Type A_
_* Associated Applications_
_* Required software/Dependencies_
_* Connectivity Requirements_
_* Interfaces and/or Exposed Services_
_### Server Type B_
_* Associated Applications_
_* Required software/Dependencies_
_* Connectivity Requirements_
_* Interfaces and/or Exposed Services_
_## Network/Security Requirements_
_* Firewall/ACL_
_* Load Balancing_
_* DNS_
_* LDAP_

_## Operations and Maintenance - Server Roles_
_### Server Type A_
_* Scheduled Jobs_
_* Manual Jobs_
_* Backup/Archive Strategy_
_* DR Strategy_
_### Server Type B_
_* Scheduled Jobs_
_* Manual Jobs_
_* Backup/Archive Strategy_
_* DR Strategy_

