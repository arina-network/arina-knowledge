# model Quality

## description
Configure and managing testing activities for software projects.


## Actors
- [Quality Engineer](/models/quality/actors/quality-engineer.md) 
- [Quality Manager](/models/quality/actors/quality-manager.md) 

## Logical Data Structure
![Quality - Logical Data Structure](/models/quality/diagrams/quality-lds.svg)


### Categories
- [Priority](/models/quality/categories/priority.md)
- [State](/models/quality/categories/state.md)
- [Result](/models/quality/categories/result.md)

### Entities
- [Test Suite](/models/quality/entities/test-suite.md)
- [Test Section](/models/quality/entities/test-section.md)
- [Test Case](/models/quality/entities/test-case.md)
- [Test Step](/models/quality/entities/test-step.md)
- [Test Plan](/models/quality/entities/test-plan.md)
- [Test Run](/models/quality/entities/test-run.md)
- [Test](/models/quality/entities/test.md)
- [Test Result](/models/quality/entities/test-result.md)

## Business Process Model

### Manage Test Suites
- Create Test Suite
- Modify Test Suite
- Destroy Test Suite
- Create Test Section
- Modify Test Section
- Destroy Test Section
- Create Test Case
- Modify Test Case
- Destroy Test Case

### Manage Test Plans
- Create Test Plan
- Create Test Run
- [Copy Test Plan](/models/quality/processes/copy-test-plan.md)
- Copy Test Run

### Run Test Plans
- [Open Test Plan](/models/quality/processes/open-test-plan.md)
- [Open Test Run](/models/quality/processes/open-test-run.md)
- [Start Test](/models/quality/processes/start-test.md)
- [Submit Test Result](/models/quality/processes/submit-test-result.md)
- [Finish Test](/models/quality/processes/finish-test.md)
- [Close Test Run](/models/quality/processes/close-test-run.md)
- [Close Test Plan](/models/quality/processes/close-test-plan.md)
