Policy for just project owners, given no groups or serice account:
{
    "bindings": [
        {
            "members": [
                "projectOwner:PROJECT"
            ],
            "role": "roles/storage.legacyBucketOwner"
        }
    ]
}

---

Policy for 2 groups, including an owner group and service account:
{
    "bindings": [
        {
            "members": [
                "projectOwner:PROJECT",
                "group:OWNER-GROUP@example.com"
            ],
            "role": "roles/storage.legacyBucketOwner"
        },
        {
            "members": [
                "group:USER-GROUP@example.com",
                "serviceAccount:WORKER@example.com"
            ],
            "role": "roles/storage.objectAdmin"
        }
    ]
}


labels: user, pipeline, project

# README

There should be a README.yaml in the top level of the bucket.

Use `hlcloud buckets readme` to print the current README to the screen. Capture, edit, and upload to a bucket.

## Current Structure

description: null
groups: []
pipeline: null
project: null
service_account: null
software_and_versions: {}
used_in_paper: null
user: null