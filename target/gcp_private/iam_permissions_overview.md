Google Cloud IAM Permission Chart for Data Engineering

For a GCP Data Engineer, especially working with BigQuery, Dataflow, Cloud Composer (Airflow), Pub/Sub, Cloud Storage, Dataproc, BigLake/Iceberg, Cloud Run, and Terraform, IAM permissions should be designed around individual services and pipeline responsibilities.

Below is a practical IAM reference covering the roles required for development, deployment, orchestration, production support, and data governance.

Important: Avoid assigning Owner, Editor, or BigQuery Admin to every Data Engineer. Follow the principle of least privilege and grant permissions at the appropriate project, dataset, bucket, or resource level.

1. Complete GCP IAM role chart – Data Engineering

The following chart covers the main services used in an enterprise data engineering environment.

A. BigQuery – Data warehouse and analytics

Role name	IAM role ID	Purpose
BigQuery Admin	roles/bigquery.admin	Full BigQuery administration
BigQuery Data Editor	roles/bigquery.dataEditor	Create, update, delete tables and datasets
BigQuery Data Viewer	roles/bigquery.dataViewer	Read tables, views and data
BigQuery Data Owner	roles/bigquery.dataOwner	Full control over dataset data and permissions
BigQuery Job User	roles/bigquery.jobUser	Execute queries and jobs
BigQuery User	roles/bigquery.user	Create jobs and certain datasets
BigQuery Read Session User	roles/bigquery.readSessionUser	Create BigQuery Storage API read sessions
BigQuery Connection User	roles/bigquery.connectionUser	Use BigQuery connections

Typical assignment:

* Developer: Data Editor + Job User.
* Analyst: Data Viewer + Job User.
* Pipeline service account: Data Editor + Job User.
* Platform administrator: BigQuery Admin.

Note: Grant Data Editor at the dataset level wherever possible, rather than the entire project.

B. Cloud Storage – Data Lake / Bronze / Silver / Gold

Role name	IAM role ID	Purpose
Storage Admin	roles/storage.admin	Manage buckets and objects
Storage Object Admin	roles/storage.objectAdmin	Create, read, update and delete objects
Storage Object Creator	roles/storage.objectCreator	Upload new objects
Storage Object Viewer	roles/storage.objectViewer	Read objects and list them
Storage Object User	roles/storage.objectUser	Object-level access for common read/write operations
Storage Bucket Viewer	roles/storage.bucketViewer	View bucket metadata
Storage Folder Admin	roles/storage.folderAdmin	Manage folders

Typical assignment:

Pipeline requirement	Recommended role
Read source files	Object Viewer
Write Bronze files	Object Creator
Read and write Silver files	Object User
Delete archived files	Object Admin
Create/manage buckets	Storage Admin

C. Dataflow – Apache Beam / Batch / Streaming

Role name	IAM role ID	Purpose
Dataflow Admin	roles/dataflow.admin	Create and manage Dataflow jobs
Dataflow Developer	roles/dataflow.developer	Develop and execute pipelines
Dataflow Worker	roles/dataflow.worker	Execute Dataflow worker operations
Dataflow Viewer	roles/dataflow.viewer	View jobs and pipeline details

Typical assignment:

* Data Engineer: Dataflow Developer.
* Dataflow worker service account: Dataflow Worker.
* Production support: Dataflow Viewer.
* Deployment administrator: Dataflow Admin.

The worker service account also needs permissions for the actual data sources and destinations, such as BigQuery, Pub/Sub and Cloud Storage. Google Cloud Documentation +1

D. Cloud Composer – Airflow orchestration

Role name	IAM role ID	Purpose
Composer Admin	roles/composer.admin	Create and manage environments
Composer User	roles/composer.user	Access Composer environments and Airflow UI
Composer Worker	roles/composer.worker	Execute Airflow task operations
Composer Environment and Storage Object Administrator	roles/composer.environmentAndStorageObjectAdmin	Manage Composer environments and associated storage objects

Typical assignment:

* Airflow developer: Composer User.
* Composer environment service account: Composer Worker.
* Platform team: Composer Admin.
* DAG execution service account: Additional service-specific permissions for BigQuery, Dataflow, GCS, etc.

E. Pub/Sub – Event-driven data pipelines

Role name	IAM role ID	Purpose
Pub/Sub Admin	roles/pubsub.admin	Manage topics and subscriptions
Pub/Sub Editor	roles/pubsub.editor	Create and modify Pub/Sub resources
Pub/Sub Publisher	roles/pubsub.publisher	Publish messages
Pub/Sub Subscriber	roles/pubsub.subscriber	Consume messages
Pub/Sub Viewer	roles/pubsub.viewer	View topics and subscriptions

Typical assignment:

* Producer service account: Publisher.
* Consumer/Dataflow service account: Subscriber.
* Pub/Sub administrator: Admin.
* Monitoring team: Viewer.

F. Dataproc – Spark / Hadoop processing

Role name	IAM role ID	Purpose
Dataproc Admin	roles/dataproc.admin	Manage Dataproc clusters and jobs
Dataproc Editor	roles/dataproc.editor	Create and modify Dataproc resources
Dataproc Worker	roles/dataproc.worker	Execute cluster and job operations
Dataproc Viewer	roles/dataproc.viewer	View cluster and job information

G. Dataplex – Data governance and catalog

Role name	IAM role ID	Purpose
Dataplex Admin	roles/dataplex.admin	Administer Dataplex resources
Dataplex Editor	roles/dataplex.editor	Create and modify Dataplex resources
Dataplex Viewer	roles/dataplex.viewer	View governance resources
Dataplex Data Reader	roles/dataplex.dataReader	Read governed data
Dataplex Data Writer	roles/dataplex.dataWriter	Write governed data

For production, also consider the specific Dataplex lake, zone, asset and data-resource permissions required by your governance design.

H. Cloud Run – API and microservices

Role name	IAM role ID	Purpose
Cloud Run Admin	roles/run.admin	Full Cloud Run administration
Cloud Run Developer	roles/run.developer	Deploy and manage services
Cloud Run Invoker	roles/run.invoker	Invoke deployed services
Cloud Run Viewer	roles/run.viewer	View service configuration

I. Secret Manager – Credentials and secrets

Role name	IAM role ID	Purpose
Secret Manager Admin	roles/secretmanager.admin	Create, update and delete secrets
Secret Manager Secret Accessor	roles/secretmanager.secretAccessor	Access secret values
Secret Manager Viewer	roles/secretmanager.viewer	View secret metadata
Secret Manager Secret Version Adder	roles/secretmanager.secretVersionAdder	Add secret versions

J. Artifact Registry and CI/CD

Role name	IAM role ID	Purpose
Artifact Registry Admin	roles/artifactregistry.admin	Manage repositories and artifacts
Artifact Registry Reader	roles/artifactregistry.reader	Pull container images and packages
Artifact Registry Writer	roles/artifactregistry.writer	Push and manage artifacts
Cloud Build Editor	roles/cloudbuild.builds.editor	Manage build configurations and builds
Cloud Build Viewer	roles/cloudbuild.builds.viewer	View build information
Cloud Deploy Admin	roles/clouddeploy.admin	Manage delivery pipelines
Cloud Deploy Developer	roles/clouddeploy.developer	Create and manage deployments

K. IAM, Service Accounts and Security

These are particularly important because most production pipeline failures are caused by missing service account permissions or impersonation permissions.

Role name	IAM role ID	Purpose
Service Account User	roles/iam.serviceAccountUser	Attach service accounts to resources
Service Account Token Creator	roles/iam.serviceAccountTokenCreator	Generate access tokens and impersonate service accounts
Service Account Admin	roles/iam.serviceAccountAdmin	Create and manage service accounts
Project IAM Admin	roles/resourcemanager.projectIamAdmin	Manage project-level IAM policies
Security Admin	roles/iam.securityAdmin	Manage IAM security policies
Security Reviewer	roles/iam.securityReviewer	Review security configurations
Service Usage Admin	roles/serviceusage.serviceUsageAdmin	Enable and disable APIs
Service Usage Consumer	roles/serviceusage.serviceUsageConsumer	Consume enabled services
Cloud KMS CryptoKey Encrypter/Decrypter	roles/cloudkms.cryptoKeyEncrypterDecrypter	Encrypt and decrypt data using KMS keys

Important differences:

* Service Account User: Allows a principal to attach a service account to a resource.
* Service Account Token Creator: Allows a principal to impersonate a service account and generate tokens.
* Service Account Admin: Allows management of service account resources.

Do not grant these three roles interchangeably.

L. Monitoring, Logging and Production Support

Role name	IAM role ID	Purpose
Logs Viewer	roles/logging.viewer	Read application and platform logs
Logs Configuration Writer	roles/logging.configWriter	Configure log-based metrics and sinks
Logging Admin	roles/logging.admin	Manage logging resources
Monitoring Viewer	roles/monitoring.viewer	View dashboards and metrics
Monitoring Editor	roles/monitoring.editor	Manage monitoring resources
Monitoring Admin	roles/monitoring.admin	Administer monitoring
Error Reporting Viewer	roles/errorreporting.viewer	View application errors
Cloud Trace User	roles/cloudtrace.user	Write trace data

M. Additional services useful for Data Engineers

GCP service	Role	IAM role ID
Cloud SQL	Client	roles/cloudsql.client
Cloud SQL	Viewer	roles/cloudsql.viewer
Bigtable	Admin	roles/bigtable.admin
Bigtable	User	roles/bigtable.user
Bigtable	Reader	roles/bigtable.reader
Datastream	Admin	roles/datastream.admin
Datastream	Viewer	roles/datastream.viewer
Compute Engine	Network User	roles/compute.networkUser
Compute Engine	Viewer	roles/compute.viewer
Eventarc	Event Receiver	roles/eventarc.eventReceiver
Cloud Scheduler	Admin	roles/cloudscheduler.admin
Cloud Scheduler	Viewer	roles/cloudscheduler.viewer
Apigee	API Admin	roles/apigee.apiAdmin

2. Recommended IAM assignment matrix by Data Engineering role

This is the most useful part when preparing an IAM access request for an enterprise data engineering project.

GCP service	Data Engineer	Tech Lead	Platform Admin	Runtime SA
BigQuery	Data Editor + Job User	Data Editor + Job User	BigQuery Admin	Data Editor + Job User
GCS	Object User	Object Admin	Storage Admin	Object User
Dataflow	Developer	Admin	Admin	Worker
Composer	User	Admin	Admin	Worker
Pub/Sub	Publisher / Subscriber	Editor	Admin	Publisher / Subscriber
Dataproc	Editor	Admin	Admin	Worker
Dataplex	Viewer / Data Writer as needed	Editor	Admin	Data Reader / Writer
Cloud Run	Developer	Admin	Admin	Invoker as needed
Secret Manager	Secret Accessor	Secret Accessor	Admin	Secret Accessor
Artifact Registry	Reader	Writer	Admin	Reader
Cloud Logging	Logs Viewer	Logs Viewer	Logging Admin	Logging Log Writer
Cloud Monitoring	Viewer	Editor	Admin	Monitoring Metric Writer
IAM	Service Account User	Service Account User	IAM Admin as authorized	No general IAM administration

This is a recommended starting matrix, not a universal mandatory role bundle. Each assignment must be adjusted for the actual pipeline operations and resource scope.

3. Practical IAM architecture for a production data pipeline

Consider a typical enterprise architecture:

GCP Data Engineering IAM architecture

Data Engineer / Tech Lead

Human identity – Google Workspace / Workforce Identity

Developer IAM roles

Cloud Composer – Airflow

Orchestration and DAG execution

Composer User / Worker

Runtime Service Accounts

Separate identities for each workload

Service-specific IAM roles

Dataflow

Dataflow Worker

BigQuery

Data Editor / Job User

Cloud Storage

Object User

Pub/Sub

Publisher / Subscriber

Bronze → Silver → Gold

Governed data processing and analytics

Key design principle: Human users should deploy and manage workloads, while runtime service accounts should execute pipelines. Do not use personal user credentials for production pipeline execution.

For example, use separate service accounts:

Service account	Responsibility
sa-composer-prod	Airflow DAG orchestration
sa-dataflow-prod	Dataflow execution
sa-bigquery-prod	BigQuery processing
sa-ingestion-prod	API and source ingestion
sa-cloudrun-prod	Cloud Run microservices

These are example naming conventions, not existing accounts.

4. IAM roles required for different Data Engineering activities

Activity	Required permissions / roles
Execute BigQuery SQL	BigQuery Job User
Create BigQuery tables	BigQuery Data Editor
Read BigQuery tables	BigQuery Data Viewer
Create Dataflow jobs	Dataflow Developer
Execute Dataflow jobs	Dataflow Worker on runtime SA
Create Composer environment	Composer Admin
Access Airflow UI	Composer User
Execute Airflow DAGs	Composer Worker and downstream service permissions
Upload files to GCS	Storage Object Creator
Read GCS files	Storage Object Viewer
Publish events	Pub/Sub Publisher
Consume events	Pub/Sub Subscriber
Access secrets	Secret Manager Secret Accessor
Deploy Cloud Run services	Cloud Run Developer
Pull Docker images	Artifact Registry Reader
Push Docker images	Artifact Registry Writer
View production logs	Logs Viewer
Monitor pipeline metrics	Monitoring Viewer
Impersonate a service account	Service Account Token Creator

5. How to check IAM permissions using gcloud

These commands are useful when debugging missing IAM permissions.

1. List all project IAM bindings

gcloud projects get-iam-policy PROJECT_ID

2. Check roles assigned to a service account

gcloud projects get-iam-policy PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:serviceAccount:SA_EMAIL" \
  --format="table(bindings.role)"

3. Describe a specific IAM role

gcloud iam roles describe roles/bigquery.dataEditor

4. List predefined roles

gcloud iam roles list

5. Check a service account

gcloud iam service-accounts describe SA_EMAIL \
  --project=PROJECT_ID

6. Grant BigQuery Job User

gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SA_EMAIL" \
  --role="roles/bigquery.jobUser"

7. Grant Dataflow Worker

gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:SA_EMAIL" \
  --role="roles/dataflow.worker"

Remember: Project-level grants are convenient but can be broader than necessary. Prefer dataset-, bucket-, topic- or resource-level grants where supported.

6. Important IAM best practices for enterprise projects

* Separate DEV, QA and PROD service accounts.
* Never use personal accounts for production pipeline execution.
* Avoid Owner and Editor roles in production.
* Prefer predefined roles over broad basic roles.
* Use custom IAM roles when predefined roles provide excessive permissions.
* Apply IAM Conditions where appropriate.
* Use Secret Manager instead of hardcoding credentials.
* Enable audit logging and periodically review IAM bindings.
* Do not assign service-agent roles to human users or ordinary workload service accounts. Google-managed service agents should retain their intended identities and roles.
* Review permissions whenever a new pipeline or service is introduced.

Google Cloud Documentation +3

7. Official Google Cloud IAM documentation

These are the primary references to bookmark:

* Complete GCP IAM roles and permissions reference⁠￼
* IAM roles overview⁠￼
* How to choose predefined IAM roles⁠￼
* BigQuery IAM roles⁠￼
* Dataflow IAM roles⁠￼
* Dataflow security and permissions⁠￼
* Cloud Storage IAM roles⁠￼

8. My recommendation: Build a Data Engineering IAM master sheet

For an enterprise project, I recommend maintaining a master IAM matrix with the following columns:

Column	Description
GCP Service	BigQuery, Dataflow, Composer, etc.
Role Name	Human-readable role
IAM Role ID	Exact roles/… identifier
Permission Scope	Organization / Project / Dataset / Bucket
Principal	User / Group / Service Account
Environment	DEV / QA / PROD
Access Type	Read / Write / Admin / Execute
Business Justification	Why the role is needed
Approval Status	Pending / Approved

This becomes useful for security audits, production deployments, onboarding new engineers and access reviews.

One important distinction: This is a comprehensive practical reference for common data engineering services, not literally every GCP IAM role. The official role catalogue contains hundreds of roles and changes as Google Cloud introduces services and permissions.

I can also prepare an Excel-based GCP IAM Master Permission Matrix covering 100+ data engineering roles, with role IDs, descriptions, scope, service accounts, DEV/QA/PROD mapping and least-privilege recommendations, suitable for sharing with your GCP COE or security team.