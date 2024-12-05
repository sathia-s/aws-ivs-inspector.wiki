## **Trigger Workflows:**

- Manually trigger the following GitHub Actions workflows in your repository with `Run Workflow` button, in the following order:

###   1.  **`01-tf-amplify.yml`:** Deploys the AWS Amplify application.
**Note:** If you're hosting the Web Application using Amplify to a desired region, you may update the value of `AWS_AMPLIFY_DEPLOYED_REGION` in the `Environment variable`.

###   2.  **`02-tf-infra.yml`:** Sets up the AWS infrastructure.
**Note:** If you're deploying infrastructure to another or additional region to inspect the IVS Channel resources, you may update the value of `TF_VAR_region` in the workflow file `02-tf-infra.yml` at the `line #6` for each run/region. And the edit can be done within the GitHub repo.

###   3.  **`03-awscli-web.yml`:** Deploys the IVS Inspector web application.
**Note:** The `AWS_AMPLIFY_APP_ID` variable is automatically set by the `01-tf-amplify.yml` workflow and used by `03-awscli-web.yml`.


![05-ClickTheRunWorkflowForEach.png](https://github.com/sathimal-aws/aws-ivs-inspector/blob/main/documentation/prerequisites_screenshots/05-ClickTheRunWorkflowForEach.png)