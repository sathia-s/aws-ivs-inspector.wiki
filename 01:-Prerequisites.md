GitHub Configuration

### 1. **Personal Access Token:**

   - Go to your GitHub profile settings > `Developer settings` > `Personal access tokens` > `Tokens (classic)`. Quick access: https://github.com/settings/tokens
   - Generate a new token with a `repo` scope (complete control of private repositories).
   - Save the token securely; you'll need it for the GitHub Actions secrets.

   ![01-PersonalAccessToken-using-Classic.png](https://github.com/sathimal-aws/aws-ivs-inspector/blob/main/documentation/prerequisites_screenshots/01-PersonalAccessToken-using-Classic.png)

   ![02-AddFollowingPermissions.png](https://github.com/sathimal-aws/aws-ivs-inspector/blob/main/documentation/prerequisites_screenshots/02-AddFollowingPermissions.png)

### 2. **Repository Workflow Permissions:**

   - In your IVS Inspector repository, go to `Settings` > `Actions` > `General`.
   - Under "Workflow permissions," select `Read and write permissions`.

   ![03-ProvideWorkflowPermissions.png](https://github.com/sathimal-aws/aws-ivs-inspector/blob/main/documentation/prerequisites_screenshots/03-ProvideWorkflowPermissions.png)

### 3. **GitHub Environment:**

   - Go to your repository's `Settings` > `Environments`.
   - Create a new environment named `ivs_inspector_backend`.

   ![04-AddNewEnvironment.png](https://github.com/sathimal-aws/aws-ivs-inspector/blob/main/documentation/prerequisites_screenshots/04-AddNewEnvironment.png)

### 4. **GitHub Actions Secrets:**

   - Navigate to IVS Inspector repository > `Settings` > `Environments`.
   - Hover and click the `ivs_inspector_backend`, which you just created at `step #3`.
   - Click `Add environment secret` in Environment secrets and add all `Secret` types. Please follow the same name.

     | Secret Name                  | Description                                                |
     | ---------------------------- | ---------------------------------------------------------- |
     | `AWS_ACCOUNT_ID`             | Your AWS Account ID                                        |
     | `AWS_ACCESS_KEY_ID`          | Temporary AWS Access Key with Administrative access        |
     | `AWS_SECRET_ACCESS_KEY`      | Temporary AWS Secret Access Key with Administrative access |
     | `AWS_S3_BUCKET_FOR_TF_STATE` | Name of the S3 bucket to store Terraform state files       |
     | `GH_PERSONAL_ACCESS_TOKEN`   | The GitHub Personal Access Token generated in step 1       |

   - Click `Add environment variable` in Environment variables and add all `Variable` types. Please follow the same name.

     | Variable Name                       | Description                                                     | Default Value                   |
     | ----------------------------------- | --------------------------------------------------------------- | ------------------------------- |
     | `AWS_S3_BUCKET_FOR_TF_STATE_REGION` | Region of the S3 bucket storing Terraform state files           |                                 |
     | `IVS_PROJECT_NAME`                  | Name for your IVS Inspector project                             | `ivs-inspector`                 |
     | `AWS_AMPLIFY_DEPLOYED_REGION`       | AWS region to deploy the web application                        |                                 |
     | `TF_VAR_region`                     | AWS region to deploy infrastructure (used in `02-tf-infra.yml`) | `ap-south-1` (modify as needed) |
