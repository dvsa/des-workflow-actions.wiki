## Description
TBC

## Workflow Triggers
### On Workflow Call
This workflow is called from the des-devops repository.

## Environment Variables
| Name                                  | Description | 
|---------------------------------------|-------------|
| GH_TOKEN | The GitHub token used for authentication |

## Inputs
| Name          | Description                                        | Options |
|---------------|----------------------------------------------------|---------|
| branch-to-delete | The release branch to delete | N/A |
| branch-to-delete | The release branch to delete | N/A |

## Notes
- This workflow assumes the presence of a `package.json` file and a `serverless.yml` file in the repository.
- It requires appropriate AWS credentials and permissions for accessing S3 and Secrets Manager.
- Release manifests are stored in AWS S3 for reference and tracking.

> [!IMPORTANT]
> A Terraform plan will need to be run for each component in UAT to generate the release tfvar files - this automatically happens as part of the Deploy UAT workflow.
