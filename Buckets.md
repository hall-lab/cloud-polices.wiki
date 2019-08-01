# CLI
The _hlcloud buckets_ command gives sub-commands to create and modify buckets conforming to Hall Lab Bucket policies. This command can be found (along with the full GCP CLI) in the halllab/hlcloud_ docker image.
## Commands
```
hlcloud buckets --help
Usage: hlcloud buckets [OPTIONS] COMMAND [ARGS]...

  Commands for Buckets

Options:
  -h, --help  Show this message and exit.

Commands:
  make           make a bucket with correct permissions and policies
  update-labels  add or update bucket labels
```
## Examples
### Make a Bucket for Collaboration
Here we make a bucket to give ownership to the 'hall-lab-supernova-users' group, with access to a collaborator collab@abc.edu.
```
hlcloud buckets make gs://mgi-test-bucket -p test-project -l test-pipeline -g hall-lab-supernova-users@wustl.edu -c collab@abc.edu
Make bucket: gs://mgi-test-bucket
Labels:
 User: mgi-user
 Project: mgi-project
 Pipeline: mgi-pipeline
Google cloud project: mgi-cloud
Running: gsutil mb gs://mgi-test-bucket
Running: gsutil iam set /tmp/iam.json gs://mgi-test-bucket
Running: gsutil label ch -l user:you -l project:test-project -l pipeline:test-pipeline gs://mgi-test-bucket
Update bucket labels...SUCCESS
Make bucket...SUCCESS
```
# Policies
## IAM Policies 
* Buckets should primarily use IAM for access management
* Google groups and service accounts should be used for ownership/access instead of individual owners
* Collaborators can be added as objectAdmin users

### You Need A Group
Since we are using Google Groups to manage, you will need to be in a group that can be used when creating a bucket. Ask Neil, Eddie, or Haley to create a group if you need one. 

## Showing Policies
Use the _hlcloud policies buckets__ command to show the current JSON bindings for our policies.``

# Labels
Required: user, pipeline, project

# README
There should be a README.yaml in the top level of the bucket.

Use `hlcloud buckets readme` to print the current README to the screen. Capture, edit, and upload to a bucket.

## Current Structure
```
description: null
groups:
- OWNER-GROUP
- OPTIONAL-USERS-GROUP
- OPTIONAL-USERS-GROUP2
pipeline: null
project: null
service_account: null
software_and_versions:
  SOFTWARE1: v0.1.0
  SOFTWARE2: v4.0.2
used_in_paper: null
user: null
```