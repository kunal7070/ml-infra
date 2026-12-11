# Resy Liquibase CI/CD – E1 Validation Proof of Concept (POC)

## 1. Objective

The objective of this POC is to validate the integration between Resy's GitHub Actions workflows and the existing AMEX Enterprise Database CI/CD platform using Liquibase.

The POC will target **one DBA-approved E1 (Staging) Aurora MySQL database** and verify that Resy can successfully invoke the enterprise database workflow, establish database connectivity, validate Liquibase changelogs, and obtain execution results.

This POC is strictly for **database validation**. It will not deploy application database changes or execute schema migration changesets.

Successful validation will provide the foundation for implementing automated database deployments across E1, E2, and E3 in a subsequent phase.

## 2. POC Scope

- Integrate Resy's GitHub Actions with the existing enterprise database CI/CD framework.
- Configure a dedicated Liquibase POC structure in the Resy repository.
- Establish approved service authentication and database connectivity.
- Execute enterprise workflow configuration checks and Liquibase validation against one approved E1 database.
- Validate database artifact generation, workflow execution, logs, and results.
- Confirm the required approval and access controls.

**Note:** Liquibase validation may create its tracking tables (`DATABASECHANGELOG` and `DATABASECHANGELOGLOCK`) if they do not already exist. Any such metadata changes must be reviewed and approved by the DBA before execution.

## 3. Proposed Workflow Architecture

The POC will follow the enterprise reusable workflow approach, with Resy's shared GitHub Actions repository acting as the integration layer between the application repository and the Enterprise Database CI/CD platform.

**Proposed execution flow:**

1. Manually trigger the POC workflow in `amex-dining/resy-api`.
2. Invoke the reusable validation workflow in `amex-dining/resy-shared-gha`.
3. Call the approved AMEX Enterprise Database CI/CD validation/build workflow.
4. Generate a deployment reference ID and perform mandatory configuration checks.
5. Build and publish the database artifact to Artifactory as supported by the selected workflow.
6. Validate database connectivity and execute Liquibase validation against the approved E1 target.
7. Capture and review the workflow execution results.

The existing enterprise platform will provide the database validation and execution capabilities. Resy will maintain the application-specific database configuration, caller workflow, and shared workflow integration.

The shared workflow approach will allow the integration to be reused by other Resy application repositories in the future.

## 4. Prerequisites and Dependencies

The following must be confirmed before executing the POC.

| Area                | Requirement                                                                                                        |
| ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Enterprise workflow | Confirm the approved reusable workflow, version, inputs and validation-only behavior.                              |
| E1 database         | Identify and obtain DBA approval for one Aurora MySQL staging database.                                            |
| Database access     | Confirm the required Liquibase user, permissions and authentication method.                                        |
| Connectivity        | Confirm that the enterprise workflow execution service (Hydra) can reach the E1 Aurora database.                   |
| GitHub access       | Confirm permissions for Resy repositories and access to enterprise reusable workflows across GitHub organizations. |
| Service credentials | Obtain or verify the approved Okta service identity and required workflow credentials.                             |
| AWS PRC membership  | Verify that the workflow initiator belongs to the required AWS PRC group associated with the database SID.         |
| Repository metadata | Confirm the Central ID/CAR details and required `.amex/buildblocks.yaml` configuration.                            |
| Artifact repository | Confirm Artifactory access and required publishing credentials.                                                    |
| Approval controls   | Confirm the applicable GitHub environment protection rules and DBA approvals.                                      |

The enterprise documentation specifies IAM database authentication for AWS Aurora, with database user configuration automated as part of cluster provisioning. The existing configuration of Resy's Aurora MySQL cluster must be verified with NGDM and the DBA team.

## 5. POC Implementation – Execution Steps

### Step 1: Confirm Enterprise CI/CD Integration Requirements

- Share the proposed E1 validation-only POC scope with NGDM.
- Confirm the supported enterprise reusable workflow for validation and artifact build.
- Verify whether the workflow supports execution against a single E1 database without requiring E2/E3 targets.
- Confirm cross-organization access from `amex-dining` to the enterprise reusable workflows in `amex-eng`.
- Confirm required workflow inputs, permissions, service credentials, runners, Artifactory integration and notification settings.
- Confirm whether the Resy shared workflow should invoke the enterprise validation/build component directly or use the standard migration workflow's `Validate Configurations` operation.
- Confirm database connectivity requirements, authentication mechanisms and any validation-side database effects.
- Identify any database onboarding or configuration activities that require assistance from NGDM.

### Step 2: Identify and Approve the E1 Database Target

- Identify the E1 Aurora MySQL database to be used for the POC.
- Obtain DBA approval for the selected database and validation scope.
- Confirm the database hostname, port, database name, AWS account, region and SID.
- Verify whether IAM database authentication is enabled on the Aurora cluster.
- Verify the availability of the enterprise Liquibase database user, associated IAM configuration and required database permissions.
- Confirm network connectivity requirements between Hydra and the selected Aurora database.
- Check whether the Liquibase tracking tables already exist.
- Obtain approval for any metadata changes validation may require.

### Step 3: Complete GitHub and Service Authentication Prerequisites

- Verify GitHub repository access and permission to invoke enterprise reusable workflows.
- Configure or verify `.amex/buildblocks.yaml` with the appropriate Central ID.
- Verify whether an existing approved Okta service identity can be used or a new service identity is required.
- Configure or verify the required GitHub Actions repository secrets:
  - `OKTA_USERNAME`
  - `OKTA_PASSWORD`
  - `OKTA_CLIENT_ID`
  - `OKTA_CLIENT_SECRET`
- Verify the required AWS PRC group membership for users triggering the workflow.
- Configure any additional enterprise API, Artifactory or Slack notification credentials required by the selected workflow.
- Verify the required GitHub Actions runner configuration.
- Configure the applicable GitHub environment protection and approval rules.

Existing approved configurations and credentials should be reused wherever applicable. All credentials must be maintained through approved secret-management mechanisms.

### Step 4: Prepare Liquibase POC Configuration

In `amex-dining/resy-api`:

- Create a dedicated POC folder for database validation.
- Add a minimal, DBA-reviewed Liquibase changelog.
- Add the required `liquibase.properties` file.
- Create `db_config.yml` using the enterprise-supported Aurora MySQL configuration format.
- Configure only the approved E1 target, subject to confirmation that the enterprise workflow supports this configuration.
- Ensure the changelog references valid SQL files and follows the required Liquibase formatting.
- Keep database passwords and other sensitive credentials out of source control.
- Ensure the POC configuration is isolated from existing application database scripts.

Proposed repository structure:

```text
resy-api/
├── .amex/
│   └── buildblocks.yaml
├── .github/
│   └── workflows/
│       └── liquibase-poc.yml
└── dbscripts-poc/
    ├── schema/
    │   └── poc.sql
    ├── db_config.yml
    ├── main_changelog.xml
    └── liquibase.properties
```

### Step 5: Configure the Shared Validation Workflow

In `amex-dining/resy-shared-gha`:

- Create a reusable database validation workflow using `workflow_call`.
- Reference the approved enterprise database CI/CD workflow at its reviewed version.
- Define the required inputs for repository configuration, source revision, scripts folder, configuration file and application metadata.
- Ensure the enterprise workflow retrieves the database scripts and configuration from the intended application repository and source revision.
- Pass authentication and artifact publishing credentials using approved GitHub Actions secret mappings.
- Restrict execution to the validation/build operation required for the POC.
- Ensure validation is enabled and deployment, promotion and rollback operations are not invoked.
- Expose the validation status and supported execution references to the calling workflow.

The shared workflow will serve as the centralized integration layer for Resy's database CI/CD implementation.

### Step 6: Configure the POC Caller Workflow

In `amex-dining/resy-api`:

- Add a dedicated GitHub Actions caller under `.github/workflows/`.
- Configure the workflow for manual execution using `workflow_dispatch`.
- Reference the reusable validation workflow in `amex-dining/resy-shared-gha`.
- Pass the approved source revision, POC folder, configuration file and required application metadata using the supported enterprise workflow inputs.
- Configure the enterprise-supported validation-only operation.
- Ensure validation is not skipped.
- Apply any required approval gate before database-connected validation.
- Do not expose database targets or deployment operations as configurable runtime inputs during the POC.
- Do not configure automatic PR merge, push-based deployment or promotion triggers.

### Step 7: Execute the E1 Validation POC

Once the prerequisites, configuration and required approvals are complete:

1. Navigate to the `resy-api` repository's GitHub Actions tab.
2. Select the dedicated Liquibase POC workflow.
3. Manually trigger the workflow using the approved source revision and E1 configuration.
4. Verify that the Resy caller successfully invokes the shared workflow and the enterprise validation/build component.
5. Verify that the deployment reference ID is generated.
6. Monitor mandatory configuration checks and database artifact generation.
7. Verify that the artifact is published to Artifactory where applicable.
8. Monitor database connectivity and Liquibase validation.
9. Confirm that validation is performed only against the approved E1 database.
10. Capture the final workflow status, deployment reference ID, execution logs and artifact reference.

The workflow must not execute Liquibase `update`, rollback, application database migration changesets or any E2/E3 operations.

### Step 8: Review and Verify POC Results

- Verify that the Resy caller, shared workflow and enterprise reusable workflow executed successfully.
- Confirm successful service authentication and database connectivity.
- Review Liquibase configuration and changelog validation results.
- Verify successful artifact publishing, where applicable.
- Confirm that execution was restricted to the approved E1 database.
- Verify that no application schema migration changesets were executed.
- Confirm that any Liquibase tracking-table effects remained within the DBA-approved scope.
- Review workflow logs and notifications for errors or configuration issues.
- Document any identified access, connectivity or configuration dependencies.

## 6. POC Success Criteria

The POC will be considered successful when:

- Resy's GitHub Actions can successfully invoke the enterprise database CI/CD workflow through `resy-shared-gha`.
- The enterprise execution service can authenticate and connect to the approved E1 Aurora MySQL database.
- Liquibase configuration and changelog validation complete successfully.
- Database artifact generation and publishing complete successfully, where applicable.
- No application schema migration changesets or unapproved database modifications occur.
- No E2 or E3 database operations are triggered.
- Workflow execution logs, deployment reference ID and validation results are available for review.
