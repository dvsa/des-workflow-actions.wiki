## Description
Builds the DES Mobile App Intune config for the selected environment utilising the des-mobile-app-config GitHub repo

## Workflow Triggers
### Manual Trigger
The workflow can be manually triggered by selecting the required environment from the GitHub Actions workflow dispatch UI.

## Environment Variables
N/A

## Inputs
| Name          | Description          | Options                |
|---------------|----------------------|------------------------|
| environment  | The environment to build the config file for | uat \| live |

## Artefacts Generated
The artefact created will be uploaded to S3 and will need to be sent to the Cloud team whenever a config change has taken place.

## Notes
The key to checkout the des-mobile-app-config private repo is stored as a secret in AWS.