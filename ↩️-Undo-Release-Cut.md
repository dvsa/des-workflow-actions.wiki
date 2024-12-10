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
> When adding a new repository to the repositories.json secret, ensure it's added at the end of the list within its corresponding component (frontend/backend). This ensures the workflow produces accurate release changelogs by accommodating the absence of prior release branches for new repositories. Note that this is currently limited to only one new repository being added to a component per release.