GCP IAM Permission Chart for Data Engineering

> Practical IAM reference for enterprise data engineering workloads on Google Cloud.
> 
> **Scope:** BigQuery, Cloud Storage, Dataflow, Cloud Composer, Pub/Sub, Dataproc, Dataplex, Cloud Run, Secret Manager, CI/CD, IAM, monitoring, and common supporting services.
> 
> **Important:** This is a practical reference for commonly used roles, not an exhaustive catalogue of every Google Cloud IAM role. Verify role availability and permissions against the current Google Cloud documentation before production use.

1. IAM principles

• Apply least privilege: grant only the permissions needed for the task.
• Prefer predefined roles over broad basic roles such as Owner, Editor, and Viewer.
• Grant roles at the narrowest supported scope: dataset, bucket, topic, secret, service, or project.
• Separate human identities from workload identities.
• Use dedicated service accounts for production workloads.
• Separate DEV, QA, and PROD identities and permissions.
• Avoid service account keys where workload identity or service account impersonation is available.
• Review IAM bindings periodically and enable appropriate audit logging.
• Do not grant Google-managed service-agent roles to human users or ordinary workload service accounts.

2. BigQuery

|Role                      |IAM role ID                     |Typical purpose                                  |
|--------------------------|--------------------------------|-------------------------------------------------|
|BigQuery Admin            |`roles/bigquery.admin`          |Broad BigQuery administration                    |
|BigQuery Data Editor      |`roles/bigquery.dataEditor`     |Create, update, and delete tables and data       |
|BigQuery Data Viewer      |`roles/bigquery.dataViewer`     |Read datasets, tables, and views                 |
|BigQuery Data Owner       |`roles/bigquery.dataOwner`      |Full control over dataset data and access        |
|BigQuery Job User         |`roles/bigquery.jobUser`        |Run query and other BigQuery jobs                |
|BigQuery User             |`roles/bigquery.user`           |Create jobs and perform permitted user operations|
|BigQuery Read Session User|`roles/bigquery.readSessionUser`|Create BigQuery Storage API read sessions        |
|BigQuery Connection User  |`roles/bigquery.connectionUser` |Use BigQuery connections                         |

Common patterns

• Query user: roles/bigquery.jobUser at project level plus roles/bigquery.dataViewer on the required datasets.
• Pipeline writer: roles/bigquery.jobUser at project level plus roles/bigquery.dataEditor on target datasets.
• Data administrator: use roles/bigquery.admin only for users who genuinely administer BigQuery.

3. Cloud Storage

|Role                  |IAM role ID                  |Typical purpose                                             |
|----------------------|-----------------------------|------------------------------------------------------------|
|Storage Admin         |`roles/storage.admin`        |Broad bucket and object administration                      |
|Storage Object Admin  |`roles/storage.objectAdmin`  |Create, read, update, and delete objects                    |
|Storage Object Creator|`roles/storage.objectCreator`|Create objects; does not grant general read or delete access|
|Storage Object Viewer |`roles/storage.objectViewer` |Read objects and list them                                  |
|Storage Object User   |`roles/storage.objectUser`   |Common object read, create, update, and delete operations   |
|Storage Bucket Viewer |`roles/storage.bucketViewer` |View bucket metadata                                        |
|Storage Folder Admin  |`roles/storage.folderAdmin`  |Manage folders where applicable                             |

Common patterns

• Read source files: roles/storage.objectViewer.
• Write new landing files: roles/storage.objectCreator.
• Read and write objects: roles/storage.objectUser.
• Delete or fully manage objects: roles/storage.objectAdmin.
• Create and administer buckets: roles/storage.admin.

4. Dataflow

|Role              |IAM role ID               |Typical purpose                         |
|------------------|--------------------------|----------------------------------------|
|Dataflow Admin    |`roles/dataflow.admin`    |Broad Dataflow administration           |
|Dataflow Developer|`roles/dataflow.developer`|Develop and manage Dataflow jobs        |
|Dataflow Worker   |`roles/dataflow.worker`   |Runtime permissions for Dataflow workers|
|Dataflow Viewer   |`roles/dataflow.viewer`   |View jobs and pipeline details          |

Common patterns

• Human developer/deployer: roles/dataflow.developer, plus any required permissions to act as the worker service account.
• Dataflow worker service account: roles/dataflow.worker and the required access to input/output resources.
• Production observer: roles/dataflow.viewer.

The worker identity may also need access to BigQuery datasets, Cloud Storage buckets, Pub/Sub topics or subscriptions, KMS keys, and other resources used by the pipeline. The Dataflow service agent is a separate Google-managed identity and should not be replaced with the worker service account.

5. Cloud Composer (Airflow)

|Role                                                 |IAM role ID                                      |Typical purpose                                                              |
|-----------------------------------------------------|-------------------------------------------------|-----------------------------------------------------------------------------|
|Composer Admin                                       |`roles/composer.admin`                           |Create and administer Composer environments                                  |
|Composer User                                        |`roles/composer.user`                            |Access Composer environments and Airflow UI, subject to Airflow authorization|
|Composer Worker                                      |`roles/composer.worker`                          |Permissions used by the Composer environment’s workload identity             |
|Composer Environment and Storage Object Administrator|`roles/composer.environmentAndStorageObjectAdmin`|Manage environments and associated storage objects                           |

Common patterns

• Airflow UI user: roles/composer.user plus the appropriate Airflow-level permissions.
• Environment service account: roles/composer.worker and downstream resource permissions needed by DAG tasks.
• Platform administrator: roles/composer.admin.

Composer IAM access does not automatically authorize every action inside Airflow. Configure Airflow access control and DAG-level execution identities appropriately.

6. Pub/Sub

|Role              |IAM role ID              |Typical purpose                    |
|------------------|-------------------------|-----------------------------------|
|Pub/Sub Admin     |`roles/pubsub.admin`     |Broad Pub/Sub administration       |
|Pub/Sub Editor    |`roles/pubsub.editor`    |Create and modify Pub/Sub resources|
|Pub/Sub Publisher |`roles/pubsub.publisher` |Publish messages to topics         |
|Pub/Sub Subscriber|`roles/pubsub.subscriber`|Consume messages from subscriptions|
|Pub/Sub Viewer    |`roles/pubsub.viewer`    |View Pub/Sub resources             |

Common patterns

• Producer identity: roles/pubsub.publisher on the required topic.
• Consumer identity: roles/pubsub.subscriber on the required subscription.
• Platform administrator: roles/pubsub.admin.

7. Dataproc

|Role           |IAM role ID            |Typical purpose                      |
|---------------|-----------------------|-------------------------------------|
|Dataproc Admin |`roles/dataproc.admin` |Broad Dataproc administration        |
|Dataproc Editor|`roles/dataproc.editor`|Create and modify Dataproc resources |
|Dataproc Worker|`roles/dataproc.worker`|Permissions for cluster/job execution|
|Dataproc Viewer|`roles/dataproc.viewer`|View clusters and jobs               |

The cluster VM service account may need additional access to Cloud Storage, BigQuery, networking, KMS, and other services used by Spark jobs.

8. Dataplex

|Role                |IAM role ID                |Typical purpose                     |
|--------------------|---------------------------|------------------------------------|
|Dataplex Admin      |`roles/dataplex.admin`     |Broad Dataplex administration       |
|Dataplex Editor     |`roles/dataplex.editor`    |Create and modify Dataplex resources|
|Dataplex Viewer     |`roles/dataplex.viewer`    |View Dataplex resources             |
|Dataplex Data Reader|`roles/dataplex.dataReader`|Read governed data where supported  |
|Dataplex Data Writer|`roles/dataplex.dataWriter`|Write governed data where supported |

Choose permissions according to the specific Dataplex capabilities and resources in use. Governance metadata access does not necessarily grant access to the underlying BigQuery or Cloud Storage data.

9. Cloud Run

|Role               |IAM role ID          |Typical purpose                     |
|-------------------|---------------------|------------------------------------|
|Cloud Run Admin    |`roles/run.admin`    |Broad Cloud Run administration      |
|Cloud Run Developer|`roles/run.developer`|Deploy and manage Cloud Run services|
|Cloud Run Invoker  |`roles/run.invoker`  |Invoke a Cloud Run service          |
|Cloud Run Viewer   |`roles/run.viewer`   |View Cloud Run resources            |

A deployer may also need roles/iam.serviceAccountUser on the runtime service account and access to the image repository. The runtime service account separately needs permissions for the resources accessed by the application.

10. Secret Manager

|Role                               |IAM role ID                             |Typical purpose                |
|-----------------------------------|----------------------------------------|-------------------------------|
|Secret Manager Admin               |`roles/secretmanager.admin`             |Administer secrets and versions|
|Secret Manager Secret Accessor     |`roles/secretmanager.secretAccessor`    |Access secret payloads         |
|Secret Manager Viewer              |`roles/secretmanager.viewer`            |View secret metadata           |
|Secret Manager Secret Version Adder|`roles/secretmanager.secretVersionAdder`|Add secret versions            |

Grant Secret Accessor on individual secrets when possible. Avoid giving applications Secret Manager Admin when they only need to read a secret.

11. Artifact Registry and CI/CD

|Service          |Role        |IAM role ID                     |Typical purpose              |
|-----------------|------------|--------------------------------|-----------------------------|
|Artifact Registry|Admin       |`roles/artifactregistry.admin`  |Administer repositories      |
|Artifact Registry|Reader      |`roles/artifactregistry.reader` |Pull images and packages     |
|Artifact Registry|Writer      |`roles/artifactregistry.writer` |Push images and packages     |
|Cloud Build      |Build Editor|`roles/cloudbuild.builds.editor`|Manage build operations      |
|Cloud Build      |Build Viewer|`roles/cloudbuild.builds.viewer`|View build information       |
|Cloud Deploy     |Admin       |`roles/clouddeploy.admin`       |Administer delivery pipelines|
|Cloud Deploy     |Developer   |`roles/clouddeploy.developer`   |Create and manage deployments|

CI/CD identities commonly need narrowly scoped permissions for build execution, Artifact Registry, deployment targets, and service account impersonation. Exact requirements depend on the pipeline and deployment model.

12. IAM and service account administration

|Role                                   |IAM role ID                                 |Typical purpose                                                     |
|---------------------------------------|--------------------------------------------|--------------------------------------------------------------------|
|Service Account User                   |`roles/iam.serviceAccountUser`              |Attach or act as a service account for supported resource operations|
|Service Account Token Creator          |`roles/iam.serviceAccountTokenCreator`      |Mint tokens and impersonate service accounts                        |
|Service Account Admin                  |`roles/iam.serviceAccountAdmin`             |Create and manage service accounts                                  |
|Project IAM Admin                      |`roles/resourcemanager.projectIamAdmin`     |Administer project IAM policies                                     |
|Security Admin                         |`roles/iam.securityAdmin`                   |Manage IAM security policies                                        |
|Security Reviewer                      |`roles/iam.securityReviewer`                |Review security configuration                                       |
|Service Usage Admin                    |`roles/serviceusage.serviceUsageAdmin`      |Enable and disable APIs                                             |
|Service Usage Consumer                 |`roles/serviceusage.serviceUsageConsumer`   |Consume enabled services                                            |
|Cloud KMS CryptoKey Encrypter/Decrypter|`roles/cloudkms.cryptoKeyEncrypterDecrypter`|Encrypt and decrypt using authorized KMS keys                       |

Important distinction

• roles/iam.serviceAccountUser: commonly used when a deployer needs to attach a service account to a resource.
• roles/iam.serviceAccountTokenCreator: used for service account impersonation and token creation.
• roles/iam.serviceAccountAdmin: manages service account resources; it is not a substitute for the other two roles.

Grant service account roles on the specific service account whenever possible. Project IAM administration should be restricted to authorized administrators.

13. Logging and monitoring

|Role                     |IAM role ID                  |Typical purpose                       |
|-------------------------|-----------------------------|--------------------------------------|
|Logs Viewer              |`roles/logging.viewer`       |Read logs                             |
|Logs Configuration Writer|`roles/logging.configWriter` |Configure log-based metrics and sinks |
|Logging Admin            |`roles/logging.admin`        |Administer logging resources          |
|Monitoring Viewer        |`roles/monitoring.viewer`    |View dashboards and metrics           |
|Monitoring Editor        |`roles/monitoring.editor`    |Create and update monitoring resources|
|Monitoring Admin         |`roles/monitoring.admin`     |Administer monitoring                 |
|Error Reporting Viewer   |`roles/errorreporting.viewer`|View application errors               |
|Cloud Trace User         |`roles/cloudtrace.user`      |Write trace data                      |

Workload identities may need service-specific write permissions to emit logs, metrics, and traces. Do not assume that a human viewer role is appropriate for a runtime service account.

14. Other useful data engineering services

|Service        |Role          |IAM role ID                   |Typical purpose                 |
|---------------|--------------|------------------------------|--------------------------------|
|Cloud SQL      |Client        |`roles/cloudsql.client`       |Connect to Cloud SQL            |
|Cloud SQL      |Viewer        |`roles/cloudsql.viewer`       |View Cloud SQL resources        |
|Bigtable       |Admin         |`roles/bigtable.admin`        |Administer Bigtable             |
|Bigtable       |User          |`roles/bigtable.user`         |Read and write Bigtable data    |
|Bigtable       |Reader        |`roles/bigtable.reader`       |Read Bigtable data              |
|Datastream     |Admin         |`roles/datastream.admin`      |Administer Datastream           |
|Datastream     |Viewer        |`roles/datastream.viewer`     |View Datastream resources       |
|Compute Engine |Network User  |`roles/compute.networkUser`   |Use shared VPC network resources|
|Compute Engine |Viewer        |`roles/compute.viewer`        |View Compute Engine resources   |
|Eventarc       |Event Receiver|`roles/eventarc.eventReceiver`|Receive events through Eventarc |
|Cloud Scheduler|Admin         |`roles/cloudscheduler.admin`  |Administer scheduler jobs       |
|Cloud Scheduler|Viewer        |`roles/cloudscheduler.viewer` |View scheduler jobs             |
|Apigee         |API Admin     |`roles/apigee.apiAdmin`       |Administer Apigee APIs          |

15. Role assignment matrix by responsibility

This is a starting point. Actual roles must be derived from the operations each identity performs.

|GCP service      |Data Engineer                                 |Tech Lead                       |Platform Admin                  |Runtime service account                    |
|-----------------|----------------------------------------------|--------------------------------|--------------------------------|-------------------------------------------|
|BigQuery         |Data Editor + Job User as needed              |Data Editor + Job User as needed|BigQuery Admin if required      |Dataset access + Job User as required      |
|Cloud Storage    |Object User or narrower role                  |Object Admin only if needed     |Storage Admin if required       |Object access appropriate to workload      |
|Dataflow         |Developer                                     |Admin if required               |Admin if required               |Dataflow Worker + data access              |
|Composer         |User                                          |Admin if required               |Admin                           |Composer Worker + task permissions         |
|Pub/Sub          |Publisher/Subscriber as needed                |Editor if required              |Admin if required               |Publisher/Subscriber as needed             |
|Dataproc         |Editor if required                            |Admin if required               |Admin if required               |Worker + data access                       |
|Dataplex         |Viewer/data access as needed                  |Editor if required              |Admin if required               |Data Reader/Writer as required             |
|Cloud Run        |Developer if required                         |Admin if required               |Admin if required               |Invoker or application resource permissions|
|Secret Manager   |Accessor on named secrets                     |Accessor on named secrets       |Admin if required               |Accessor on named secrets                  |
|Artifact Registry|Reader                                        |Writer if publishing            |Admin if required               |Reader if pulling images                   |
|Logging          |Logs Viewer                                   |Logs Viewer                     |Logging Admin if required       |Appropriate log-writing permissions        |
|Monitoring       |Monitoring Viewer                             |Monitoring Editor if needed     |Monitoring Admin if required    |Metric-writing permissions as needed       |
|IAM              |Service Account User on specific SAs if needed|Same, if needed                 |IAM administration as authorized|No general IAM administration              |

16. Example production pipeline identity design

Use separate identities for separate workloads. Example names only:

|Service account    |Responsibility           |Example access                                                                                   |
|-------------------|-------------------------|-------------------------------------------------------------------------------------------------|
|`sa-composer-prod` |Airflow orchestration    |Composer runtime permissions and permission to invoke required workload identities, if configured|
|`sa-dataflow-prod` |Dataflow worker execution|Dataflow Worker + input/output resource access                                                   |
|`sa-ingestion-prod`|API/source ingestion     |Only required source, GCS, Pub/Sub, or secret access                                             |
|`sa-cloudrun-prod` |Cloud Run application    |Only required application resource access                                                        |
|`sa-deploy-prod`   |CI/CD deployment         |Deployment permissions + Service Account User on designated runtime identities                   |

A typical flow:

Data Engineer / CI-CD identity
          |
          v
Cloud Composer (Airflow)
          |
          v
Workload service accounts
          |
          +--> Dataflow
          +--> Cloud Storage
          +--> Pub/Sub
          +--> BigQuery
          +--> Cloud Run
          |
          v
Bronze --> Silver --> Gold

The Composer environment identity, DAG task identity, Dataflow worker identity, Cloud Run runtime identity, and Google-managed service agents are distinct concepts. Identify the actual principal used by each operation before assigning roles.

17. Common IAM troubleshooting commands

Set variables first:

export PROJECT_ID="your-project-id"
export SA_EMAIL="service-account@your-project-id.iam.gserviceaccount.com"

View project IAM policy

gcloud projects get-iam-policy "$PROJECT_ID"

Filter roles granted to a service account

gcloud projects get-iam-policy "$PROJECT_ID" \
  --flatten="bindings[].members" \
  --filter="bindings.members:serviceAccount:$SA_EMAIL" \
  --format="table(bindings.role)"

This command shows project-level bindings only. It does not show every inherited, dataset-level, bucket-level, resource-level, or conditional permission.

Describe a predefined role

gcloud iam roles describe roles/bigquery.dataEditor

List predefined roles

gcloud iam roles list

Describe a service account

gcloud iam service-accounts describe "$SA_EMAIL" \
  --project="$PROJECT_ID"

Example: grant BigQuery Job User

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$SA_EMAIL" \
  --role="roles/bigquery.jobUser"

Example: grant Dataflow Worker

gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:$SA_EMAIL" \
  --role="roles/dataflow.worker"

> Run IAM-changing commands only after approval. Prefer resource-level grants when supported and validate the exact permission requirement before applying a role.

18. Suggested IAM access request fields

For access reviews and security approvals, record:

|Field                 |Description                                                              |
|----------------------|-------------------------------------------------------------------------|
|GCP service           |BigQuery, Dataflow, Composer, etc.                                       |
|Role name             |Human-readable role                                                      |
|IAM role ID           |Exact `roles/...` identifier                                             |
|Principal             |User, Google Group, or service account                                   |
|Resource              |Organization, folder, project, dataset, bucket, topic, secret, or service|
|Environment           |DEV, QA, or PROD                                                         |
|Access type           |Read, write, execute, deploy, or administer                              |
|Business justification|Why the access is needed                                                 |
|Approver              |Authorized owner or security approver                                    |
|Review date           |Next access review date                                                  |
|Status                |Requested, approved, rejected, or revoked                                |

19. Official Google Cloud documentation

• IAM roles and permissions
• Predefined roles
• BigQuery access control
• Dataflow security and permissions
• Cloud Composer access control
• Cloud Storage IAM
• Pub/Sub access control
• Dataplex access control
• Cloud Run IAM
• Secret Manager access control
• Service account impersonation

20. Maintenance

When adding or changing a role:

1. Confirm the role ID and included permissions in the official IAM documentation.
2. Confirm the principal and exact resource scope.
3. Document the business justification and approver.
4. Test in DEV or QA before production.
5. Update this file and record the change in Git history.

