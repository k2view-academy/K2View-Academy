# K2deployer Change Log

**Version 1.8.43**
* Enhancements
  * **Passwordless Fabric System Database (AWS and GCP)**  
    Added opt-in IAM authentication for the Fabric system database on AWS RDS and GCP Cloud SQL, enabled by setting `MANAGED_DB_IAM_AUTH=true` in the agent secret. Applies to newly created spaces only; the default remains user/password authentication.
  * **IAM authentication applicability**  
    IAM authentication is available for Spaces running Fabric 8.5.4_88 or later on AWS and Fabric 8.5.5_14 or later on GCP. Azure-managed PostgreSQL has supported IAM authentication since Fabric 8.2.0. Other Spaces use username/password authentication, allowing a single site to support both authentication modes.
  * **Managed Database Version on GCP**  
    `MANAGED_DB_VERSION` now accepts a plain version number on GCP (for example, `18`), as on AWS and Azure.
  * **Clearer Logs**  
    Cloud SDK log output is reduced unless `DEBUG=true` is set, and a failed database setup step is logged with its name and the cloud error.

* Fixes
  * **Cloud SQL Creation**  
    The Deployer now waits for Cloud SQL instance creation to complete, retries when another operation is in progress, and reuses an existing instance when a job is re-run.

* Security
  * The Deployer image is now based on Amazon Linux 2023 minimal, reducing the number of installed OS packages.
  * Updated kubectl to v1.37.4 to address Common Vulnerabilities and Exposures (CVE).

**Version 1.8.41**
* Spaces created with an in-cluster PostgreSQL pod now use a non-superuser as the default database user
* dependencies updated to address security vulnerabilities

**Version 1.8.31**
* Addresses Common Vulnerabilities and Exposures (CVE)
  
**Version 1.8.27**
* This release incorporates the latest version of the K2cloud Helm charts
* Includes also an operating system patch

**Version 1.8.26**
* Enhancements
  * **Azure App Registration Support**  
    Added support for Azure App Registration integration.
  * **Federated Credentials for Multi-Tenant Applications**  
    Introduced federated credential binding for multi-tenant Azure App Registrations, while preserving backward compatibility with existing logic.

* Fixes
  * **Offline Helm Chart Fix**  
    Resolved an issue in offline Helm deployments related to the `storage.allocated_amount` configuration parameter.

**Version 1.8.25**
* Fixes quoting issues with annotation values containing placeholders that affected the ability to 1) resolve a certificate name used by AGIC and 2) perform correct PostgreSQL URL expansion for a managed Azure PostgreSQL database.
* Addresses Common Vulnerabilities and Exposures (CVE) in K2deployer. 
