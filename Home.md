# AT4DX Documentation

**AT4DX** (Advanced Techniques for Salesforce DX) is a framework built on fflib and force-di that enables enterprise-scale, metadata-driven development with true package modularity.

## Read the Docs in Order

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 0 | [Getting Started](Intro) | What AT4DX is, why it exists, who it's for |
| 1 | [DI Concepts](DI-Concepts) | What dependency injection is and how AT4DX implements it |
| 2 | [Architecture Layers](Architecture-Layers) | The AEP package pyramid and where your code belongs |
| 3 | [Selector Field Injection](Selector-Field-Injection) | Querying cross-package fields without coupling |
| 4 | [Selector Method Injection](Selector-Method-Injection) | Adding package-specific queries without creating another selector |
| 5 | [Domain Process Injection](Domain-Process-Injection) | Injecting criteria and actions into domain processing via DomainProcessCoordinator |
| 6 | [Application Factory Injection](Application-Factory-Injection) | The four core factories: Selector, Domain, Service, UnitOfWork |
| 7 | [Practical Sales Example](Practical-Sales-Example) | End-to-end walkthrough of a complete Sales App scenario |
| 8 | [Cross-Domain Patterns](Cross-Domain-Patterns) | The same patterns applied in Marketing and Service apps |
| 9 | [Testing Patterns](Testing-Patterns) | Unit and integration testing with factory mocks |

**Quick reference**: [Reference](Reference) — metadata types, key classes, common errors

---

## Framework Reference

- [[Frameworks]] — fflib, force-di, and at4dx core
- [[Environment-Setup]] — setting up a scratch org
- [[Subscription-Based-Platform-Events]] — cross-package event distribution via Platform Events
- [[Test-Data-Builder-Field-Injection]] — injecting required field values into test data

---

*AT4DX was created by [@ImJohnMDaniel](https://twitter.com/ImJohnMDaniel) and [@Stohn777](https://twitter.com/stohn777).*
*[Dreamforce 2018 session](https://www.salesforce.com/video/3621083/) · [Slidedeck (PDF)](https://drive.google.com/open?id=1YQU3z6YJmDaTUeAu4X8KHGABaKp_Lg3a)*
