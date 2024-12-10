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
| tag-to-delete | The release tag to delete | N/A |
| delete-release-branch | Whether to delete the release branch | true \| false |
| delete-release-tag | Whether to delete the release tag | true \| false |
| release-type | The release branch to delete | frontend \| backend \| full |

## Notes
- TBC

> [!IMPORTANT]
> Any new repositories added to the repositories.json secret should be added at the end of the list within their corresponding component. This will ensure that the workflow continues to produce an accurate release changelog for each repository. Without this feature, the workflow will fail when a new repository is added because when creating a new release from a previous release branch, the previous release branch won't exist in that repository. This is limited to one repository being added per release for each component within the repositories.json secret. 