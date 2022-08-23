# Getting started guide for data engineering tools
This is a getting started guide for well adopted data engineering tools

## Ingestion
* Kafka
* Kafka - Advanced
* Kinesis
* confluent connect
* Secor


# Create service account for abc 
resource "google_service_account" "abc" {
  account_id   = "abc-svc-account"
  display_name = "abc to access bigquery dataset with read, write and list permission"
}

# Generate a service key for the us to use.
resource "google_service_account_key" "abc_key" {
  service_account_id = google_service_account.abc.name
}

resource "google_project_iam_custom_role" "abc_load_data_to_bigquery" {
  role_id     = "abc_to_bigquery"
  title       = "abc load to bigquery"
  description = "Allow abc to load data into our bliss_point_media dataset"
  permissions = ["bigquery.tables.create", "bigquery.tables.get", "bigquery.jobs.create", "bigquery.tables.updateData",
    "bigquery.tables.list", "bigquery.tables.update", "bigquery.jobs.get", "bigquery.jobs.list", "bigquery.jobs.create",
    "bigquery.bireservations.get", "bigquery.capacityCommitments.get", "bigquery.tables.create", "bigquery.datasets.get",
  "bigquery.tables.getData"]
}

resource "google_service_account_iam_binding" "delegated_bliss_point_media_sa" {
  service_account_id = google_service_account.abc.name
  role               = google_project_iam_custom_role.abc_load_data_to_bigquery.id

  members = [
    "serviceAccount:${google_service_account.abc.email}",
  ]
}

resource "google_project_iam_binding" "abc" {
  role = "roles/bigquery.user"

  members = [
    "serviceAccount:${google_service_account.abc.email}",
  ]
}