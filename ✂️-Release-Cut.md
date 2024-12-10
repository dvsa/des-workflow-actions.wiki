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
| base-branch | The name of the base branch to create the release branch from | N/A |
| release-branch | The name of the release branch to be created | N/A |
| create-release-branch | Whether to create the release branch | true \| false |
| create-release-tag | Whether to create the release tag | true \| false |
| release-type | What repositories to perform actions on | frontend \| backend \| full |

## Notes
- TBC

> [!IMPORTANT]
> When updating the repositories.json secret to add an additional repository, do not replace the first object in the corresponding component array (frontend/backend) as the release tag & branch history is pulled from the first object in the component array. 