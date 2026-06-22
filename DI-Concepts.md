# Dependency Injection Fundamentals

Dependency injection separates requesting a capability from constructing its implementation. AT4DX applies that separation through force-di, custom metadata, and the framework-supplied `Application` factories.

## Hardcoded Construction

This service constructs its collaborators and configuration directly:

```apex
public class SalesAccountService {
    public void processAccounts(Set<Id> accountIds) {
        AccountsSelector selector = new AccountsSelector();
        List<Account> accounts = selector.selectById(accountIds);

        update accounts;
    }
}
```

The problems are construction coupling, test substitution, and duplicated runtime configuration. The problem is not that Sales has a declared dependency on `org-common`; that is an intentional downward package dependency. The problem is constructing the selector directly instead of resolving it through the configured factory.

## AT4DX Resolution

The same service delegates construction and Unit of Work configuration:

```apex
public class SalesAccountService implements ISalesAccountService {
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

`AccountsSelector.newInstance()` is a typed convenience wrapper around `Application.Selector.newInstance(Account.SObjectType)`; it does not call the Apex constructor. Tests can replace the factory result with `Application.Selector.setMock(...)`.

## The Four Factory Boundaries

### Selector

```apex
public static IAccountsSelector newInstance() {
    return (IAccountsSelector)
        Application.Selector.newInstance(Account.SObjectType);
}
```

Each SObject has one selector binding. Common methods are declared on that selector:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectById(accountIds);
```

Application-specific methods are supplied without another selector class:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectInjection(
    SelectLargeAccountsSelectorMethod.class,
    params
);
```

### Domain

```apex
IApplicationSObjectDomain domain = Application.Domain.newInstance(accounts);
```

Each SObject has one domain binding, such as `Account → AccountDomain.Constructor`. Sales, Marketing, and Service add domain behavior with Criteria and Action injection, not domain subclasses.

### Service

```apex
ISalesAccountService service = (ISalesAccountService)
    Application.Service.newInstance(ISalesAccountService.class);
```

Consumers compile against the service interface. If Sales and Marketing share it, the interface belongs in `sales-marketing-common`; Marketing does not depend on the Sales implementation package.

### Unit of Work

```apex
IApplicationSObjectUnitOfWork uow =
    Application.UnitOfWork.newInstance();
uow.register((List<SObject>) accounts);
uow.commitWork();
```

`ApplicationFactory_UnitOfWorkBinding__mdt` supplies the supported SObjects and insertion order. AT4DX code uses `register(...)`, including its list and parent-related overloads.

## Other Injection Mechanisms

AT4DX also injects behavior and data into the singular selector/domain classes:

| Need | Mechanism |
|---|---|
| Add downstream fields to selector queries | FieldSet binding through `SelectorConfig_FieldSetInclusion__mdt` |
| Add a package-specific selector query | `selectInjection(...)` or `selectQueryLocatorInjection(...)` |
| Add package-specific domain rules | Criteria and Actions through `DomainProcessBinding__mdt` |

This prevents `if (sales)`, `if (marketing)`, and similar context branching from accumulating in Org Common.

## Metadata Resolution

```mermaid
flowchart LR
    C[AccountsSelector.newInstance] --> F[Application.Selector factory]
    F --> I[force-di]
    I --> B[(SelectorBinding: Account → AccountsSelector)]
    B --> S[IAccountsSelector instance]
    S --> M{Method}
    M -->|common| D[selectById]
    M -->|package-specific| X[selectInjection]
```

The related metadata types are:

- `ApplicationFactory_SelectorBinding__mdt`
- `ApplicationFactory_DomainBinding__mdt`
- `ApplicationFactory_ServiceBinding__mdt`
- `ApplicationFactory_UnitOfWorkBinding__mdt`

Custom metadata deploys with packages, so the runtime wiring is source-controlled.

## Testing Substitution

```apex
IAccountsSelector selector =
    (IAccountsSelector) mocks.mock(IAccountsSelector.class);
IApplicationSObjectUnitOfWork uow =
    (IApplicationSObjectUnitOfWork)
        mocks.mock(IApplicationSObjectUnitOfWork.class);

Application.Selector.setMock(Account.SObjectType, selector);
Application.UnitOfWork.setMock(uow);
```

The production method still uses `AccountsSelector.newInstance()` and `Application.UnitOfWork.newInstance()`. Factory mocks replace the resolved instances without changing production constructors.

## Next Steps

→ [Architecture Layers](Architecture-Layers)
