The Zer0 Name Service is a hierarchal NFT based domain naming system.

# How zNS Works

Each domain in zNS is represented by an ERC721 NFT and has it's own unique identifier known as a *zNA* (Zer0 Name Address) which is a human-readable name (for example `0://wilder.wheels`)

All domains in zNS must be children of another domain (except for the root domain `0://`.)

**Network domains** are those which are direct children of the root domain, ie `0://wilder` would be a *network domain*.

## Domain Hierarchy

You can imagine zNS domains organized in a tree like structure:

![image](https://user-images.githubusercontent.com/3459787/183750520-c560a209-361b-423a-8f49-5968c8de551e.png)

Each domain has a parent (except for the root) and domains may also have children.

## Domain Ownership

Domains are independent of one another, and thus have independent owners.

> Owning the domain `0://wilder` does not mean you own or have control over `0://wilder.wheels` (a subdomain of `0://wilder`.)  
> ie. The owner of `0://wilder.wheels` may transfer, sell, trade, or perform a variety of other option on their domain without the permission of the owner of `0://wilder`

## Storage of Domains

zNS domains are stored in multiple ERC721 contracts to allow for certain zNS domains to be distinguished from one another via contract address.  
This pattern is commonly seen on marketplaces such as OpenSea or NFT collection tracking websites which use the contract address which an NFT exists in to distinguish multiple collections.

![image](https://user-images.githubusercontent.com/3459787/183751833-72cf6e2f-7854-4cbe-bddd-9368030d9962.png)

As such there are multiple **zNS Registrar's** deployed which contain the ERC721 NFT's of zNS domains.

There also exists a single **zNS Hub** which provides utility functions to orchestrate and tie together the multiple zNS Registrars.

### Mapping of zNS Domains to different Smart Contracts

Typically zNS domains are stored in the same smart contract as their sibling zNS domains.
For instance `0://wilder.wheels` and `0://wilder.craft` would be stored in the same smart contract.

The below diagram illustrates which zNS Registrars (the rectangular containers) zNS domains (the ovals) are stored in.

![image](https://user-images.githubusercontent.com/3459787/183753309-81942dc5-362c-4917-83e1-9f53a3290e4b.png)

Multiple levels (in depth) of subdomains can be stored in the same smart contract if desired.
ie. subdomains of a domain can be stored in the same zNS Registrar as the parent domain.
> For instance in the above diagram you can see that `0://sky.pools`, `0://sky.pools.hot`, and `0://sky.pools.cold` all are stored in the same zNS Registrar.

### Subdomain Registrars

The zNS Registrar which stores the subdomains of a given domain is called a **subdomain registrar**.
For instance in the above diagram, the `0://wilder Registrar` is the *subdomain registrar* of the `0://wilder` domain.
By extension, the `0://sky Registrar` is the subdomain registrar of `0://sky.pools`, `0://sky.pools.hot`, and `0://sky.pools.cold` domains.

**All subdomains of a given domain must exist in the same** zNS Registrar.
You cannot have some subdomains be in one subdomain registrar and other domains in a second subdomain registrar.
Similarly, you cannot have some subdomains be in the zNS registrar of the parent domain, and other subdomain in a different registrar.

# What is a zNA

A Zer0 Name Address (zNA) is another word used to describe a single zNS Domain.  
For instance, `0://wilder.frank` is one zNA while `0://wilder.bob` is another zNA.

"zNA" is interchangeable with "zNS domain" or "domain".

# Data Associated with a zNA

Each zNA has a set of data that is associated with it.

## Information stored on-chain

This data is stored on chain, either in the base ERC721 contract, or in the `DomainRecord` struct.

| Name  | Description |
| ----- | ----------- |
| Id    | The id of the zNA |
| Owner | Who currently owns this zNA |
| Minter| Who minted this zNA |
| Metadata Locked | Is the metadata locked |
| Metadata Locked By | If the metadata is locked, who locked it. |
| Controller Creator | Which zNS controller created the zNA |
| Royalty Amount | Requested % royalty should be given to the minter on sales. |
| Parent Id | The id of the zNA's parent |
| Subdomain Contract | The address of the zNS Registrar which contains this zNA's children domains. May be null |
| Domain Group | The id of the domain group this zNA belongs to |
| Domain Group Index | The index / id of this zNA inside of the domain group |
| MetadataUri | The metadata URI for the zNA, used only if `Domain Group` is not set |

## Off-chain information

This data must be derived from off-chain events

| Name  | Description |
| ----- | ----------- |
| Name  | The name of the zNA, ie `0://wilder.cats` |
| Label | The label of the zNA, for instance if the zNA is `0://wilder.cats.meow` then the label would be `meow` |
| Label Hash | The hash of the `Label` |


# Domain Locking

Some attributes of a Domain can be locked, preventing them from being changed.
When a domain is locked, only the user that locked the domain can unlock the domain.
To unlock a domain a user must also own the domain.

When a domain is locked the following attributes cannot be changed:

- Metadata Uri
- Royalty Amount

# Deployment Process

To deploy zNS the following steps must be taken:

1. Deploy a zNS Registrar Proxy Beacon
1. Deploy a zNS Hub
1. Deploy the initial (root) zNS Registrar
1. Add the root zNS Registrar to the zNS Hub

You can find a script that does this process here: https://github.com/zer0-os/zNS/blob/master/scripts/v1.1/deploy-v1.1.ts

# Associated Infrastructure

There is a zNS Subgraph (https://github.com/zer0-os/zNS-subgraph) which is being deprecated in favor of the data store.

# Pitfalls, Known Issues, and Warnings

## Contract Size

zNS is a complex system and as such contains quite a bit of code.
Ethereum Mainnet smart contracts can only be 24KB in size, which the zNS Registrar contract has just about hit.
This could be solved possible by delegating more zNS functionality to auxiliary smart contracts, such as royalty management.
Additionally the code could be refactored and some utility functionality removed.

## Stack Depth when creating domains

The code to create new domains is somewhat frail.
Due to the introduction of the zNS Hub, desired backward compatibility, and singular transaction with high gas efficiency when minting new domains, the code is pretty frail.
Additions of new stack variables (either through declaration or function parameters) could result in a stack too deep compiler error.
There is no easy work around to this, and defaults, or the requirement of multiple transactions to mint may become a necessity in the future.

## Events

During the evolution of the code base more types of smart contract events were introduced.
Some existing events needed to be modified, for instance, additional parameters added, or some removed.

### DomainCreated event

During development the event named `DomainCreated` was modified in a way that made event reading very difficult.

Currently the event is

```
event DomainCreated(
    uint256 indexed id,
    string label,
    uint256 indexed labelHash,
    uint256 indexed parent,
    address minter,
    address controller,
    string metadataUri,
    uint256 royaltyAmount
  );
```

However it used to be

```
event DomainCreated(
    uint256 indexed id,
    string name,
    uint256 indexed nameHash,
    uint256 indexed parent,
    address minter,
    address controller
  );
```

To get a full history of domains created, both versions of the event will need to be parsed.
The original version of the event is not included in the code due to naming confliction.

### zNS 1.1 and on

After zNS 1.1, which added subdomain contracts to the zNS protocol, many events started to be forwarded to the zNS Hub.  

Since it's difficult to read events from multiple contracts, especially when that number of contracts could grow infinitely, we decided it was better to have all events emitted by a single "hub" similar to other web3 protocols.
As such many events stopped being emitted from the "original" zNS Registrar and then were emitted by the zNS Hub contract.

Events in the zNS Hub follow the naming convention `EE<type><version>` where `EE` stands for "Event Emitter", `type` is the type of event, and `version` is the version of the event (ie "V1", "V2".)

Anytime an existing event needed to be modified, a new version of that event would be created and used instead.
The old version of the event would be preserved in the code for backward compatibility in the generated ABI of the smart contract, so that it would be easier to parse those events.

ERC721 events are still emitted on the Registrar contracts so that the zNS Registrar contracts are compliant with the ERC 721 standard.

## Controllers

Only addresses which are marked as `controllers` are allowed to create new zNS domains, domain groups, or modify domain groups.
Controllers **need to implement their own access control** to prevent users from performing operations that they shouldn't be able to.

For instance a controller that allows users to create subdomains on domains they (the user) owns should have business logic which validates that the calling user owns the parent domain.

## "Legacy/Default" Registrar vs Subdomain Contracts

During the zNS 1.1 upgrade when the concept of "subdomain contracts" was added.
This allowed for subdomains of a domain to be stored inside of a separate smart contract.

These subdomain contracts are created via the Beacon Proxy pattern, which allows for every subdomain contract to be updated at the same time.

The original zNS Registrar however does not use the Beacon Proxy pattern.
Instead, it is still a Transparent Proxy, which means that it must be upgraded independently from the subdomain contracts.

Thus to ensure a proper upgrade happens, both the "legacy" registrar and all the subdomain contract registrars must be upgraded.

## Post upgrade operations

A note on when a function needs to be called post upgrade.
This is easy to do when it's jus the root registrar you need to call a function on (to complete the upgrade process) but it becomes very difficult when you need to call a function on all the subdomain contracts.

Functionality should ideally be written so that calling a function to complete an upgrade isn't required.


