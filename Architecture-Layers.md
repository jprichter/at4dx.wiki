# Architecture Layers (The AEP Pyramid)

AT4DX supports a layered package architecture in which shared policy moves downward and application-specific behavior is added through injection. The important detail is that a layer is not necessarily one package. In particular, **Business Common is a category containing any number of purpose-scoped common packages**.

## Package Graph, Not One Common Chain

```mermaid
flowchart TB
    SALES[Sales App]
    MARKETING[Marketing App]
    SERVICE[Service App]

    SM[sales-marketing-common\nshared only by Sales + Marketing]
    SS[sales-service-common\nshared only by Sales + Service]
    ORG[org-common\none selector + one domain per SObject]
    UNIVERSAL[universal-common]
    FRAMEWORKS[fflib · force-di · AT4DX]

    SALES --> SM
    SALES --> SS
    MARKETING --> SM
    SERVICE --> SS
    SM --> ORG
    SS --> ORG
    ORG --> UNIVERSAL
    UNIVERSAL --> FRAMEWORKS
```

`marketing-app` does not depend on `sales-service-common`, and `service-app` does not depend on `sales-marketing-common`. A new common package is justified only by a real shared dependency boundary; there is no singular package named `business-common` that every application must consume.

Dependencies point downward. Lower packages never reference their consumers.

## The Five Layers

### 1. Frameworks

Framework packages provide reusable infrastructure:

- fflib selectors, domains, mocks, and Unit of Work
- force-di bindings and injector
- AT4DX application factories, selector injection, and domain process injection

Org-specific schema and policy do not belong here.

### 2. Universal Common

Universal Common contains reusable patterns that do not reference org schema. Examples include test builders, validation helpers, and abstract application conventions.

If code names `Account`, `Case`, or a custom field, it belongs higher in the graph.

### 3. Org Common

Org Common owns org-wide SObject infrastructure. For each SObject there is exactly:

- one selector class, such as `AccountsSelector`;
- one domain class, such as `AccountDomain`;
- one selector factory binding; and
- one domain constructor binding.

The selector contains queries that are truly common to all consumers, such as `selectById`. The domain contains invariants that apply everywhere. Neither is subclassed to create Sales, Marketing, or Service variants.

```apex
public interface IAccountsSelector extends IApplicationSObjectSelector {
    List<Account> selectById(Set<Id> accountIds);
}

public with sharing class AccountsSelector
    extends ApplicationSObjectSelector
    implements IAccountsSelector {

    public static IAccountsSelector newInstance() {
        return (IAccountsSelector)
            Application.Selector.newInstance(Account.SObjectType);
    }

    public Schema.SObjectType getSObjectType() {
        return Account.SObjectType;
    }

    public override List<Schema.SObjectField> getSObjectFieldList() {
        return new List<Schema.SObjectField>{
            Account.Id,
            Account.Name,
            Account.Type,
            Account.AnnualRevenue,
            Account.OwnerId
        };
    }

    private List<Schema.SObjectField> getAdditionalSObjectFieldList() {
        return new List<Schema.SObjectField>();
    }

    public List<Account> selectById(Set<Id> accountIds) {
        return (List<Account>) selectSObjectsById(accountIds);
    }
}
```

The corresponding binding remains stable:

```text
ApplicationFactory_SelectorBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountsSelector
  Priority__c:       10
```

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

```text
ApplicationFactory_DomainBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountDomain.Constructor
```

### 4. Business Common Packages

Business Common packages contain schema and contracts shared by a specific set of business packages. Their names should expose that boundary:

- `sales-marketing-common` contains schema and contracts used by both Sales and Marketing.
- `sales-service-common` contains schema and contracts used by both Sales and Service.

For example, `sales-marketing-common` might own `Account.EngagementSegment__c` because both applications compile against it. `sales-service-common` might own `Account.CustomerTier__c` because Sales and Service share that concept. Marketing receives no dependency on `CustomerTier__c`, and Service receives no dependency on `EngagementSegment__c`.

Business Common packages do **not** add alternate selector or domain classes. Shared fields are added to queries with [Selector Field Injection](Selector-Field-Injection). A query needed only by one consumer is added with [Selector Method Injection](Selector-Method-Injection). Business rules are added to the one domain through Criteria and Action bindings.

### 5. Business Packages

Business packages contain application-specific orchestration and behavior:

- selector method injectable classes;
- domain Criteria and Action classes;
- service implementations;
- application-specific fieldsets and injection metadata; and
- `DomainProcessBinding__mdt` records.

For example, Sales can add a large-account query without creating `SalesAccountsSelector`:

```apex
SelectLargeAccountsSelectorMethod.Parameters params =
    new SelectLargeAccountsSelectorMethod.Parameters();
params.minimumRevenue = 1000000;

List<Account> accounts = AccountsSelector.newInstance().selectInjection(
    SelectLargeAccountsSelectorMethod.class,
    params
);
```

Likewise, Sales adds `LargeAccountCriteria` and `MarkStrategicAccountAction` to `AccountDomain` using `DomainProcessBinding__mdt`; it does not create `SalesAccountDomain`.

## Two Kinds of Selector Extension

Field and method injection solve different package-boundary problems:

| Need | Mechanism | Owner |
|---|---|---|
| Add downstream fields to every Account query | Fieldset + `SelectorConfig_FieldSetInclusion__mdt` | Package that owns the fields |
| Add an application-specific Account query | `AbstractSelectorMethodInjectable` + `selectInjection(...)` | Consuming business package |
| Run an existing common query | Method on `IAccountsSelector` / `AccountsSelector` | Org Common |

Common selector methods are called directly without storing a selector local:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectById(accountIds);
```

Application-specific methods are injected:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectInjection(
    SelectBySloganSelectorMethod.class,
    params
);
```

## Runtime Account Update

1. The Org Common Account trigger invokes `AccountDomain`.
2. `ApplicationSObjectDomain` automatically asks `DomainProcessCoordinator` for matching bindings.
3. Sales-owned Criteria and Actions run when their Sales bindings match.
4. Marketing-owned Criteria and Actions run when their Marketing bindings match.
5. Both sets of behavior use the same `AccountDomain`; neither package subclasses it.
6. A service uses `AccountsSelector.newInstance().selectById(...)` for common queries or `selectInjection(...)` for its own query method.
7. Changes are staged with AT4DX `uow.register(...)` and committed in metadata-defined order.

## Placement Decision

```text
Reusable without any org schema?
  yes -> Framework or Universal Common
  no  -> continue

Selector/domain infrastructure or invariant for one SObject across the org?
  yes -> Org Common (the singular selector/domain)
  no  -> continue

Schema or contract shared by a specific set of business packages?
  yes -> a purpose-named Business Common package for exactly those consumers
  no  -> continue

Application-specific query or rule?
  yes -> the Business Package, using selector-method or domain-process injection
```

Start application-specific behavior in the business package. Move schema or contracts into a newly named Business Common package only when another business package genuinely shares them.

## Next Steps

- [Selector Field Injection](Selector-Field-Injection)
- [Selector Method Injection](Selector-Method-Injection)
- [Domain Process Injection](Domain-Process-Injection)
