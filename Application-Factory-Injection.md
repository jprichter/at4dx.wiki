# Application Factory Injection

AT4DX supplies one `Application` entry point with four factories: Selector, Domain, Service, and UnitOfWork. force-di resolves their implementations from custom metadata.

## Factory Summary

| Factory | Call | Binding metadata | Result |
|---|---|---|---|
| Selector | `Application.Selector.newInstance(SObjectType)` | `ApplicationFactory_SelectorBinding__mdt` | `IApplicationSObjectSelector` |
| Domain | `Application.Domain.newInstance(records)` | `ApplicationFactory_DomainBinding__mdt` | `IApplicationSObjectDomain` |
| Service | `Application.Service.newInstance(Type)` | `ApplicationFactory_ServiceBinding__mdt` | Requested service interface |
| UnitOfWork | `Application.UnitOfWork.newInstance()` | `ApplicationFactory_UnitOfWorkBinding__mdt` | `IApplicationSObjectUnitOfWork` |

## Selector Factory

Register the one selector for each SObject:

```text
ApplicationFactory_SelectorBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountsSelector
  Priority__c:       10
```

Business applications do not register competing Sales or Marketing selectors. Fields are extended with [Selector Field Injection](Selector-Field-Injection), and query methods are extended with [Selector Method Injection](Selector-Method-Injection).

The concrete selector normally exposes a typed static wrapper:

```apex
public static IAccountsSelector newInstance() {
    return (IAccountsSelector)
        Application.Selector.newInstance(Account.SObjectType);
}
```

Call a common method inline:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectById(accountIds);
```

Call a package-specific method inline through injection:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectInjection(
    SelectLargeAccountsSelectorMethod.class,
    params
);
```

Selector `Priority__c` still controls force-di resolution when a legitimate implementation replacement is installed. It is not a mechanism for creating an app-specific selector per SObject.

### Mocking

```apex
IAccountsSelector selector =
    (IAccountsSelector) mocks.mock(IAccountsSelector.class);
Application.Selector.setMock(Account.SObjectType, selector);
```

Production code continues calling `AccountsSelector.newInstance()`, which returns the mock during the test.

## Domain Factory

Register exactly one domain constructor per SObject:

```text
ApplicationFactory_DomainBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountDomain.Constructor
```

`To__c` names the `Constructor` inner class, not the domain class itself.

```apex
public with sharing class AccountDomain extends ApplicationSObjectDomain {
    public AccountDomain(List<SObject> records) {
        super(records);
    }

    public class Constructor implements fflib_SObjectDomain.IConstructable {
        public fflib_SObjectDomain construct(List<SObject> records) {
            return new AccountDomain(records);
        }
    }
}
```

There is no `SalesAccountDomain` or `MarketingAccountDomain`. Those packages inject Criteria and Actions into `AccountDomain` with `DomainProcessBinding__mdt`.

Wrap records when application code needs the domain explicitly:

```apex
IApplicationSObjectDomain domain = Application.Domain.newInstance(accounts);
```

An Account trigger uses the one domain class:

```apex
trigger AccountTrigger on Account (
    before insert, before update, before delete,
    after insert, after update, after delete, after undelete
) {
    fflib_SObjectDomain.triggerHandler(AccountDomain.class);
}
```

`ApplicationSObjectDomain` automatically runs matching trigger-context domain process bindings after its base lifecycle handling. Do not add a Sales domain subclass just to invoke the coordinator.

### Mocking

```apex
IApplicationSObjectDomain domain =
    (IApplicationSObjectDomain) mocks.mock(IApplicationSObjectDomain.class);
Application.Domain.setMock(domain);
```

## Service Factory

A service interface defines a callable package boundary:

```text
ApplicationFactory_ServiceBinding__mdt
  BindingInterface__c: ISalesAccountService
  To__c:               SalesAccountService
  Priority__c:         10
```

```apex
public interface ISalesAccountService {
    void processAccounts(Set<Id> accountIds);
}

public with sharing class SalesAccountService
    implements ISalesAccountService {

    public void processAccounts(Set<Id> accountIds) {
        List<Account> accounts =
            AccountsSelector.newInstance().selectById(accountIds);

        IApplicationSObjectUnitOfWork uow =
            Application.UnitOfWork.newInstance();
        uow.register((List<SObject>) accounts);
        uow.commitWork();
    }
}
```

Resolve the implementation through its interface:

```apex
ISalesAccountService service = (ISalesAccountService)
    Application.Service.newInstance(ISalesAccountService.class);
service.processAccounts(accountIds);
```

If Sales and Marketing both compile against this contract, place the interface in `sales-marketing-common`. That does not imply Service depends on that package.

### Mocking

```apex
ISalesAccountService service =
    (ISalesAccountService) mocks.mock(ISalesAccountService.class);
Application.Service.setMock(ISalesAccountService.class, service);
```

## UnitOfWork Factory

Unit of Work bindings define the supported SObjects and dependency order:

```text
ApplicationFactory_UnitOfWorkBinding__mdt
  Account      BindingSequence__c=10
  Opportunity  BindingSequence__c=20
  Order__c     BindingSequence__c=30
  OrderItem__c BindingSequence__c=40
```

Use the AT4DX registration API:

```apex
IApplicationSObjectUnitOfWork uow =
    Application.UnitOfWork.newInstance();

uow.register((List<SObject>) accounts);
uow.register(newOpportunity, Opportunity.AccountId, parentAccount);
uow.commitWork();
```

AT4DX exposes `register(SObject)`, `register(List<SObject>)`, and the parent-related overload. Documentation and application code should not substitute fflib's `registerDirty(...)` or `registerNew(...)` methods.

### Mocking

```apex
IApplicationSObjectUnitOfWork uow =
    (IApplicationSObjectUnitOfWork)
        mocks.mock(IApplicationSObjectUnitOfWork.class);
Application.UnitOfWork.setMock(uow);

((IApplicationSObjectUnitOfWork) mocks.verify(uow, 1))
    .register((List<SObject>) expectedAccounts);
```

## Combined Flow

```mermaid
flowchart LR
    S[Sales service] --> AS[AccountsSelector.newInstance]
    AS --> SB[(Account → AccountsSelector)]
    AS --> Q{Query kind}
    Q -->|common| CM[selectById]
    Q -->|Sales-specific| IM[selectInjection]
    S --> U[Application.UnitOfWork]
    U --> UB[(SObject dependency order)]
    U --> DML[register + commitWork]
    DML --> T[Account trigger]
    T --> AD[AccountDomain]
    AD --> DP[Injected Criteria + Actions]
```

## `Application` Is Framework Code

AT4DX ships `Application`; application packages do not construct or maintain their own fflib factory maps. Its factory methods delegate to `di_Injector.Org`, which reads the deployed binding metadata. Application packages supply the binding records and call the shared factories.

## Next Steps

→ [Practical Sales Example](Practical-Sales-Example)
