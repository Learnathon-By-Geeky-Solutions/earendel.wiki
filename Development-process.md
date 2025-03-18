**Development Practices**
- Domain-Driven Design (DDD)
- Command Query Responsibility Segregation (CQRS)
- Vertical Slice Architecture
- Event-Driven Communication


### Development Process

- **Coding Standards**: Adhere to C# and Angular best practices.
- **Branching Strategy**: Use feature branches and pull requests.
- **Testing**: Write unit and integration tests for new features.
- **Documentation**: Update relevant docs with changes.


# Development Process
The application is developed using modified Feature model. Developers cannot commit to master branch. All features are developed in feature branches. A feature can then be merged into master using Pull/merge request.

All branches must be named using the following conventions :

* feature/issue-{number} : use for application new features
* bugfix/issue-{number} : use for fixing application bugs / issues

**examples :**

* feature/issue-15469
* bugfix/issue-15469

Developers should follow the following steps :

* Updated the master : git pull origin master
* create feature branch : git chekout -b feature/issue-15469
* Develop the specified requirements
* commit and Push the code
* Raise a Pull request when the code meets [Checklist](https://github.com/shekhargulati/project-wiki-template/blob/master/03-development-process/(#pr-checklist))
* Ask one of the pears for the review
* Address the required review comments
* After the review squash-merge the PR

## PR Checklist :

* code done as per the requirements. It should meet the acceptance criteria.
* unit tests done for all business components
* Integration test done the specified REST APIs
* Build is passing