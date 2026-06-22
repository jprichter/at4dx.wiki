# Cross-Domain Patterns: Marketing and Service

Marketing and Service use the same singular-selector and singular-domain model as Sales. Package-specific behavior is injected rather than implemented by subclassing selectors or domains.

## Package Boundaries

```mermaid
flowchart TB
    SALES[sales-app]
    MARKETING[marketing-app]
    SERVICE[service-app]
    SM[sales-marketing-common\nshared Account schema + service contracts]
    SS[sales-service-common\nshared Account/Case schema + service contracts]
    ORG[org-common\nAccountsSelector · AccountDomain\nCasesSelector · CaseDomain]

    SALES --> SM
    SALES --> SS
    MARKETING --> SM
    SERVICE --> SS
    SM --> ORG
    SS --> ORG
```

Marketing has no dependency on `sales-service-common`; Service has no dependency on `sales-marketing-common`.

## Stable Org Common Classes

All three applications use the same Account classes:

- `AccountsSelector` for common Account queries;
- `AccountDomain` for Account lifecycle and injected processes.

Service uses the corresponding singular Case classes:

- `CasesSelector` for common Case queries;
- `CaseDomain` for Case lifecycle and injected processes.

Application packages do not deploy competing selector or domain bindings.

## Marketing: Account Method Injection

Marketing registers its fields through `MarketingAccountFields` and `SelectorConfig_FieldSetInclusion__mdt`, then owns its query behavior:

```apex
public inherited sharing class SelectByEngagementScoreSelectorMethod
    extends AbstractSelectorMethodInjectable
    implements ISelectorMethodInjectable {

    public List<SObject> selectQuery() {
        Parameters params = (Parameters) getParameters();
        Decimal minimumScore = params.minimumScore;

        return Database.query(
            newQueryFactory()
                .setCondition(
                    Account.EngagementScore__c + ' >= :minimumScore'
                )
                .toSOQL()
        );
    }

    public class Parameters implements ISelectorMethodParameterable {
        public Decimal minimumScore;
    }
}
```

```apex
SelectByEngagementScoreSelectorMethod.Parameters params =
    new SelectByEngagementScoreSelectorMethod.Parameters();
params.minimumScore = 70;

List<Account> accounts = AccountsSelector.newInstance().selectInjection(
    SelectByEngagementScoreSelectorMethod.class,
    params
);
```

There is no `MarketingAccountsSelector` binding.

## Marketing: Account Domain Injection

Marketing attaches its policy to `AccountDomain`:

```apex
public class LowEngagementAccountCriteria implements IDomainProcessCriteria {
    private List<Account> records;

    public IDomainProcessCriteria setRecordsToEvaluate(List<SObject> records) {
        this.records = (List<Account>) records;
        return this;
    }

    public List<SObject> run() {
        List<SObject> matches = new List<SObject>();
        for (Account account : records) {
            if (account.EngagementScore__c == null ||
                account.EngagementScore__c < 30) {
                matches.add(account);
            }
        }
        return matches;
    }
}

public class EnqueueNurtureSequenceAction
    extends DomainProcessAbstractAction {

    public override void runInProcess() {
        for (SObject record : this.records) {
            ((Account) record).NurtureStatus__c = 'Needs Outreach';
        }
    }
}
```

```text
DomainProcessBinding__mdt — Account / TriggerExecution / Before_Update
  100.10 Criteria LowEngagementAccountCriteria
  100.20 Action   EnqueueNurtureSequenceAction
```

There is no `MarketingAccountDomain`.

## Service: Case Method Injection

Org Common provides `CasesSelector.newInstance().selectById(caseIds)`. Service adds an overdue query as an injectable:

```apex
public inherited sharing class SelectOverdueCasesSelectorMethod
    extends AbstractSelectorMethodInjectable
    implements ISelectorMethodInjectable {

    public List<SObject> selectQuery() {
        Parameters params = (Parameters) getParameters();
        DateTime cutoff = DateTime.now().addHours(-params.hoursOverdue);

        return Database.query(
            newQueryFactory()
                .setCondition(
                    Case.Status + ' != \'Closed\' AND ' +
                    Case.CreatedDate + ' < :cutoff'
                )
                .toSOQL()
        );
    }

    public class Parameters implements ISelectorMethodParameterable {
        public Integer hoursOverdue;
    }
}
```

```apex
SelectOverdueCasesSelectorMethod.Parameters params =
    new SelectOverdueCasesSelectorMethod.Parameters();
params.hoursOverdue = 24;

List<Case> cases = CasesSelector.newInstance().selectInjection(
    SelectOverdueCasesSelectorMethod.class,
    params
);
```

There is no `ServiceCasesSelector`.

## Service: Case Domain Injection

```apex
public class OverdueCaseCriteria implements IDomainProcessCriteria {
    private List<Case> records;

    public IDomainProcessCriteria setRecordsToEvaluate(List<SObject> records) {
        this.records = (List<Case>) records;
        return this;
    }

    public List<SObject> run() {
        DateTime cutoff = DateTime.now().addHours(-24);
        List<SObject> matches = new List<SObject>();
        for (Case caseRecord : records) {
            if (caseRecord.Status != 'Closed' &&
                caseRecord.CreatedDate < cutoff) {
                matches.add(caseRecord);
            }
        }
        return matches;
    }
}

public class EscalateToManagerAction extends DomainProcessAbstractAction {
    public override void runInProcess() {
        for (SObject record : this.records) {
            Case caseRecord = (Case) record;
            caseRecord.EscalationLevel__c = 'Manager';
            caseRecord.Priority = 'High';
        }
    }
}
```

```text
DomainProcessBinding__mdt — Case / TriggerExecution / Before_Update
  100.10 Criteria OverdueCaseCriteria
  100.20 Action   EscalateToManagerAction
```

These classes are injected into `CaseDomain`; there is no `ServiceCaseDomain`.

## Cross-App Service Contracts

If Marketing needs a Sales-owned capability, place the shared interface in `sales-marketing-common`. Both apps compile against the contract; only Sales supplies the implementation binding.

If Service needs a Sales-owned capability, place that contract in `sales-service-common`. This does not make Marketing depend on it.

```apex
ISalesAccountService salesService = (ISalesAccountService)
    Application.Service.newInstance(ISalesAccountService.class);
Map<Id, String> statuses =
    salesService.getAccountStatuses(accountIds);
```

This is an appropriate direct dependency on a shared contract package, not a dependency on the Sales implementation package.

## Service Orchestration

```apex
public with sharing class ServiceCaseService
    implements IServiceCaseService {

    public void handleEscalation(Set<Id> caseIds) {
        List<Case> cases = CasesSelector.newInstance().selectById(caseIds);

        Set<Id> accountIds = new Set<Id>();
        for (Case caseRecord : cases) {
            accountIds.add(caseRecord.AccountId);
        }
        accountIds.remove(null);

        if (!accountIds.isEmpty()) {
            ISalesAccountService salesService = (ISalesAccountService)
                Application.Service.newInstance(ISalesAccountService.class);
            Map<Id, String> statuses =
                salesService.getAccountStatuses(accountIds);

            for (Case caseRecord : cases) {
                if (statuses.get(caseRecord.AccountId) == 'Strategic') {
                    caseRecord.EscalationLevel__c = 'Executive';
                }
            }
        }

        IApplicationSObjectUnitOfWork uow =
            Application.UnitOfWork.newInstance();
        uow.register((List<SObject>) cases);
        uow.commitWork();
    }
}
```

## Comparison

| Concern | Sales | Marketing | Service |
|---|---|---|---|
| Primary SObject | Account | Account | Case |
| Singular selector | `AccountsSelector` | `AccountsSelector` | `CasesSelector` |
| App-specific query | `SelectLargeAccountsSelectorMethod` | `SelectByEngagementScoreSelectorMethod` | `SelectOverdueCasesSelectorMethod` |
| Singular domain | `AccountDomain` | `AccountDomain` | `CaseDomain` |
| Example Criteria | `LargeAccountCriteria` | `LowEngagementAccountCriteria` | `OverdueCaseCriteria` |
| Example Action | `MarkStrategicAccountAction` | `EnqueueNurtureSequenceAction` | `EscalateToManagerAction` |
| Relevant Business Common | both pairwise packages | `sales-marketing-common` | `sales-service-common` |

## Next Steps

→ [Testing Patterns](Testing-Patterns)
