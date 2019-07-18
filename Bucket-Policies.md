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


README [yaml]
groups, service accounts
description
in-use-by users
used in paper
software versions

