# Practical Sales Example: End-to-End Walkthrough

This example combines the package layers, the singular selector/domain rule, selector field and method injection, domain Criteria/Actions, application factories, and AT4DX Unit of Work.

## Scenario

Sales must:

1. Load Accounts by ID for normal workflows.
2. Run a Sales-only query for Accounts above a revenue threshold.
3. Classify updated Accounts as Strategic or Standard.
4. Notify an external system about Strategic Accounts.
5. Register service-managed changes through the AT4DX Unit of Work.

## Package Dependencies

Sales participates in two different Business Common boundaries:

```mermaid
flowchart TB
    SALES[sales-app]
    MARKETING[marketing-app]
    SERVICE[service-app]
    SM[sales-marketing-common\nEngagementSegment__c]
    SS[sales-service-common\nCustomerTier__c]
    ORG[org-common\nAccountsSelector + AccountDomain]

    SALES --> SM
    SALES --> SS
    MARKETING --> SM
    SERVICE --> SS
    SM --> ORG
    SS --> ORG
```

Marketing does not depend on `sales-service-common`; Service does not depend on `sales-marketing-common`. These are two packages in the Business Common layer, not variants of a singular `business-common` package.

## What Lives Where

| Artifact | Package | Reason |
|---|---|---|
| `IAccountsSelector`, `AccountsSelector` | `org-common` | The one Account selector |
| `AccountDomain` | `org-common` | The one Account domain |
| `Account.EngagementSegment__c` | `sales-marketing-common` | Shared by Sales and Marketing |
| `Account.CustomerTier__c` | `sales-service-common` | Shared by Sales and Service |
| `SalesAccountFields` fieldset | `sales-app` | Adds fields needed by Sales queries |
| `SelectLargeAccountsSelectorMethod` | `sales-app` | Sales-only query behavior |
| `LargeAccountCriteria`, `SmallAccountCriteria` | `sales-app` | Sales-owned domain rules |
| `MarkStrategicAccountAction`, `MarkStandardAccountAction` | `sales-app` | Sales-owned domain actions |
| `NotifyExternalSystemAction` | `sales-app` | Sales-owned asynchronous action |
| `ISalesAccountService`, `SalesAccountService` | `sales-app` | Sales orchestration contract and implementation |

There is no `SalesAccountsSelector` and no `SalesAccountDomain`.

## Org Common: The Singular Account Selector

```apex
public interface IAccountsSelector extends IApplicationSObjectSelector {
    List<Account> selectById(Set<Id> accountIds);
}
```

```apex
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
            Account.OwnerId,
            Account.BillingCountry,
            Account.Status__c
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

```text
ApplicationFactory_SelectorBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountsSelector
  Priority__c:       10
```

Common queries call the method directly and do not keep a selector local:

```apex
List<Account> accounts = AccountsSelector.newInstance().selectById(accountIds);
```

## Org Common: The Singular Account Domain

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

    public override void onBeforeUpdate(Map<Id, SObject> existingRecords) {
        for (Account account : (List<Account>) getRecords()) {
            if (String.isBlank(account.BillingCountry)) {
                account.BillingCountry = 'US';
            }
        }
    }
}
```

```text
ApplicationFactory_DomainBinding__mdt
  BindingSObject__c: Account
  To__c:             AccountDomain.Constructor
```

`ApplicationSObjectDomain` already invokes `DomainProcessCoordinator` for trigger operations. Sales injects behavior into this class through metadata rather than subclassing it.

## Sales Field Injection

Sales owns a fieldset containing the downstream fields its queries must return:

```text
Account.SalesAccountFields
  SalesStage__c
  ExpectedRevenue__c
  EngagementSegment__c
  CustomerTier__c
```

```text
SelectorConfig_FieldSetInclusion__mdt
  BindingSObject__c: Account
  FieldsetName__c:   SalesAccountFields
```

Every query built by `AccountsSelector` now includes those fields without referencing them in Org Common.

## Sales Selector Method Injection

The large-account query belongs to Sales, so it is an injectable method rather than a method on a second selector:

```apex
public inherited sharing class SelectLargeAccountsSelectorMethod
    extends AbstractSelectorMethodInjectable
    implements ISelectorMethodInjectable {

    public List<SObject> selectQuery() {
        Parameters params = (Parameters) getParameters();
        Decimal minimumRevenue = params.minimumRevenue;

        fflib_QueryFactory queryFactory = newQueryFactory();
        queryFactory.setCondition(
            Account.AnnualRevenue + ' >= :minimumRevenue'
        );
        queryFactory.addOrdering(
            Account.AnnualRevenue,
            fflib_QueryFactory.SortOrder.DESCENDING
        );
        return Database.query(queryFactory.toSOQL());
    }

    public class Parameters implements ISelectorMethodParameterable {
        public Decimal minimumRevenue;
    }
}
```

The call site passes the method class explicitly; no selector-method metadata binding is required:

```apex
SelectLargeAccountsSelectorMethod.Parameters params =
    new SelectLargeAccountsSelectorMethod.Parameters();
params.minimumRevenue = 1000000;

List<Account> largeAccounts = AccountsSelector.newInstance().selectInjection(
    SelectLargeAccountsSelectorMethod.class,
    params
);
```

See [Selector Method Injection](Selector-Method-Injection) for QueryLocator and testing variants.

## Sales Domain Criteria

```apex
public class LargeAccountCriteria implements IDomainProcessCriteria {
    private List<Account> records;

    public IDomainProcessCriteria setRecordsToEvaluate(List<SObject> records) {
        this.records = (List<Account>) records;
        return this;
    }

    public List<SObject> run() {
        List<SObject> matches = new List<SObject>();
        for (Account account : records) {
            if (account.AnnualRevenue != null &&
                account.AnnualRevenue > 1000000) {
                matches.add(account);
            }
        }
        return matches;
    }
}
```

```apex
public class SmallAccountCriteria implements IDomainProcessCriteria {
    private List<Account> records;

    public IDomainProcessCriteria setRecordsToEvaluate(List<SObject> records) {
        this.records = (List<Account>) records;
        return this;
    }

    public List<SObject> run() {
        List<SObject> matches = new List<SObject>();
        for (Account account : records) {
            if (account.AnnualRevenue == null ||
                account.AnnualRevenue <= 1000000) {
                matches.add(account);
            }
        }
        return matches;
    }
}
```

## Sales Domain Actions

Before-trigger actions mutate the records directly:

```apex
public class MarkStrategicAccountAction extends DomainProcessAbstractAction {
    public override void runInProcess() {
        for (SObject record : this.records) {
            ((Account) record).Status__c = 'Strategic';
        }
    }
}
```

```apex
public class MarkStandardAccountAction extends DomainProcessAbstractAction {
    public override void runInProcess() {
        for (SObject record : this.records) {
            ((Account) record).Status__c = 'Standard';
        }
    }
}
```

The asynchronous notification action reads the same criteria-filtered records:

```apex
public class NotifyExternalSystemAction extends DomainProcessAbstractAction {
    public override void runInProcess() {
        System.enqueueJob(
            new StrategicAccountNotifyQueueable((List<Account>) this.records)
        );
    }
}
```

## Domain Process Bindings

Strategic and Standard are mutually exclusive, so they use separate integer sequences:

```text
Sequence 100 — Account / TriggerExecution / Before_Update
  100.10 Criteria LargeAccountCriteria
  100.20 Action   MarkStrategicAccountAction

Sequence 200 — Account / TriggerExecution / Before_Update
  200.10 Criteria SmallAccountCriteria
  200.20 Action   MarkStandardAccountAction

Sequence 300 — Account / TriggerExecution / After_Update
  300.10 Criteria LargeAccountCriteria
  300.20 Action   NotifyExternalSystemAction
           ExecuteAsynchronous__c=true
```

Each entry is a `DomainProcessBinding__mdt` record with:

```text
Type__c:                         Criteria or Action
ClassToInject__c:                class shown above
RelatedDomainBindingSObject__c:  Account
ProcessContext__c:               TriggerExecution
TriggerOperation__c:             Before_Update or After_Update
OrderOfExecution__c:             decimal shown above
IsActive__c:                     true
```

No Sales domain subclass or custom trigger hook is needed.

## Sales Service

```apex
public interface ISalesAccountService {
    void processAccountUpdates(Set<Id> accountIds);
    List<Account> findLargeAccounts(Decimal minimumRevenue);
}
```

```apex
public with sharing class SalesAccountService
    implements ISalesAccountService {

    public void processAccountUpdates(Set<Id> accountIds) {
        List<Account> accounts =
            AccountsSelector.newInstance().selectById(accountIds);

        if (accounts.isEmpty()) {
            return;
        }

        IApplicationSObjectUnitOfWork uow =
            Application.UnitOfWork.newInstance();
        uow.register((List<SObject>) accounts);
        uow.commitWork();
    }

    public List<Account> findLargeAccounts(Decimal minimumRevenue) {
        SelectLargeAccountsSelectorMethod.Parameters params =
            new SelectLargeAccountsSelectorMethod.Parameters();
        params.minimumRevenue = minimumRevenue;

        return AccountsSelector.newInstance().selectInjection(
            SelectLargeAccountsSelectorMethod.class,
            params
        );
    }
}
```

```text
ApplicationFactory_ServiceBinding__mdt
  BindingInterface__c: ISalesAccountService
  To__c:               SalesAccountService
  Priority__c:         10
```

The AT4DX UoW API intentionally uses `register(...)` for new and changed record lists. Do not substitute fflib's `registerDirty(...)` or `registerNew(...)` in AT4DX examples.

## Runtime Flow

```mermaid
sequenceDiagram
    participant S as SalesAccountService
    participant AS as AccountsSelector
    participant IM as SelectLargeAccountsSelectorMethod
    participant U as AT4DX UnitOfWork
    participant T as AccountTrigger
    participant D as AccountDomain
    participant C as DomainProcessCoordinator

    S->>AS: newInstance().selectById(ids)
    AS-->>S: Accounts with injected fields
    S->>U: register(accounts)
    S->>U: commitWork()
    U->>T: Account DML
    T->>D: one Account domain
    D->>C: automatic trigger-context processing
    C->>C: Criteria filter, then Actions execute

    S->>AS: newInstance().selectInjection(method, params)
    AS->>IM: query factory + parameters
    IM-->>S: Sales-specific query results
```

## Focused Tests

Test common selector calls by mocking `IAccountsSelector`:

```apex
IAccountsSelector selector =
    (IAccountsSelector) mocks.mock(IAccountsSelector.class);

mocks.startStubbing();
mocks.when(selector.selectById(accountIds)).thenReturn(expectedAccounts);
mocks.stopStubbing();

Application.Selector.setMock(Account.SObjectType, selector);
```

Test injected calls by stubbing the inherited method on the same interface:

```apex
mocks.startStubbing();
mocks.when(selector.selectInjection(
    SelectLargeAccountsSelectorMethod.class,
    params
)).thenReturn(expectedAccounts);
mocks.stopStubbing();
```

Test Criteria and Actions independently, then use `DomainProcessCoordinator.setMockDomainProcessBindings(...)` for coordinator integration. Construct `AccountDomain`, not an app-specific domain:

```apex
AccountDomain domain = new AccountDomain(accounts);
new DomainProcessCoordinator(domain).processDomainLogicInjections(
    DomainProcessConstants.PROCESS_CONTEXT.TriggerExecution,
    System.TriggerOperation.Before_Update
);
```

Verify UoW registration with the AT4DX method:

```apex
((IApplicationSObjectUnitOfWork) mocks.verify(mockUow, 1))
    .register((List<SObject>) expectedAccounts);
```

## Resulting Boundaries

- Org Common remains the single owner of `AccountsSelector` and `AccountDomain`.
- Business Common packages expose only schema and contracts shared by their actual consumers.
- Sales adds fields through fieldset injection.
- Sales adds its query through selector method injection.
- Sales adds domain behavior through Criteria and Actions.
- AT4DX registers records through `uow.register(...)`.

Next: [Cross-Domain Patterns](Cross-Domain-Patterns).
