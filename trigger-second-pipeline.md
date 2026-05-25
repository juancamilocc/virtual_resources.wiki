# Trigger Secondary Azure Pipeline with Status Validation

In this guide, you will learn how to implement an Azure DevOps pipeline that triggers a second pipeline, validates its status, and completes the main pipeline only after the second pipeline finishes. This pattern is useful when you must enforce a specific execution order across separate pipeline logic.

You can find all files used for this guide in this [repo](https://github.com/juancamilocc/virtual_resources/tree/main/trigger-second-pipeline-azure).

## Requirements

* To have a [DevOps Organization in Azure](https://azure.microsoft.com/en-us/products/devops).

## General Diagram

![General Diagram](useful-tools/images/trigger-second-pipeline/general-diagram.jpeg)

## Defining Repository and Branches

The repository manages two branches: `main` and `secondbranch`.

### `main` branch

This branch contains the following structure:

```bash
├── DevOps
│   └── templates
│       └── invoke-second-pipeline.yaml
└── azure-pipeline.yaml
```

`DevOps/templates/invoke-pipeline.yaml`

```yaml
parameters:
  - name: targetPipeline
    type: string
    displayName: "provide target pipeline"

  - name: targetBranch
    type: string
    displayName: "provide target branch"

steps:
- task: Bash@3
  name: Invoke_Second_Pipeline
  displayName: 'Invoke Second Pipeline from specific branch'
  env:
    AZURE_DEVOPS_EXT_PAT: $(System.AccessToken)
  inputs:
    targetType: 'inline'
    script: |
      set -euo pipefail

      TARGET_PIPELINE_NAME="${{ parameters.targetPipeline }}"
      TARGET_BRANCH_NAME="${{ parameters.targetBranch }}"

      az devops configure --defaults organization=$(System.CollectionUri) project=$(System.TeamProject)

      echo "Triggering pipeline '$TARGET_PIPELINE_NAME' on branch '$TARGET_BRANCH_NAME'..."
      target_run_pipeline=$(az pipelines run \
        --name "$TARGET_PIPELINE_NAME" \
        --branch "$TARGET_BRANCH_NAME" \
        -o json)

      target_run_id=$(echo $target_run_pipeline | jq -r '.id')

      while true; do

        sleep 30

        build_info=$(az pipelines build show \
          --id $target_run_id \
          --detect true \
          -o json)

        target_status_info=$( echo "$build_info" | jq -r '.status')

        result=$(echo "$build_info" | jq -r '.result')

        echo "Current Status: $target_status_info..."

        if [ "$target_status_info" == "completed" ]; then
          echo "Target pipeline finished with result: $result"

          if [ "$result" == "succeeded" ]; then
            exit 0
          else
            echo "Target pipeline failed or was cancelled."
            exit 1
          fi
        fi
      done
```

Let's review the key components.

#### Input Parameters

* `targetPipeline`: Name of the pipeline to trigger.
* `targetBranch`: Branch where the target pipeline will run.

#### Azure DevOps CLI Configuration

```bash
az devops configure --defaults organization=$(System.CollectionUri) project=$(System.TeamProject)
```

* Sets the default organization and project context.
* Ensures all subsequent CLI commands run within the correct scope.

#### Triggering the Target Pipeline and Extracting the Run ID

```bash
az pipelines run \
  --name "$TARGET_PIPELINE_NAME" \
  --branch "$TARGET_BRANCH_NAME" \
  -o json

target_run_id=$(echo $target_run_pipeline | jq -r '.id')
```

* Starts the specified pipeline on the selected branch.
* Outputs JSON data.
* Extracts the triggered run ID with `jq`.

#### Target Pipeline Status Validation

```bash
if [ "$target_status_info" == "completed" ]; then
    echo "Target pipeline finished with result: $result"

    if [ "$result" == "succeeded" ]; then
    exit 0
    else
    echo "Target pipeline failed or was cancelled."
    exit 1
    fi
fi
```

* Checks the pipeline status every 30 seconds and retrieve build details
* If the status is `completed` and `succeeded` exits with 0 (success).

With this configured, the template is included in the main pipeline.

`azure-pipeline.yaml`

```yaml
trigger:
  - $(Build.SourceBranchName)

pool:
  vmImage: 'ubuntu-latest'

parameters:
  - name: targetPipeline
    type: string
    displayName: "provide target pipeline"
    default: 'Second-Pipeline'

  - name: targetBranch
    type: string
    displayName: "provide target branch"
    default: 'secondbranch'

  - name: skipInvoking
    type: boolean
    displayName: "invoke second pipeline"
    default: true

stages:

- stage: Test
  displayName: Test
  jobs:

    - job: Test1
      steps:
      - task: Bash@3
        inputs:
          targetType: 'inline'
          script: |
            echo "First stage..."

- stage: Invoke_Second_Pipeline
  displayName: 'Invoke Second Pipeline'
  dependsOn: Test
  condition: and(succeeded(), eq(${{ parameters.skipInvoking }}, true))
  jobs:

    - job: InvokeSecondPipeline
      displayName: 'Invoke Second Pipeline'
      steps:
        - template: DevOps/templates/invoke-second-pipeline.yaml
          parameters:
            targetPipeline: ${{ parameters.targetPipeline }}
            targetBranch: ${{ parameters.targetBranch }}
```

Let's review the main stages.

#### Test Stage

This stage simulates a prior stage to create a dependency.

#### Invoke_Second_Pipeline Stage

This stage calls the template and passes the required parameters.

### `secondbranch` branch

The `secondbranch` branch contains a single pipeline that simulates the secondary execution by printing a message and sleeping for 30 seconds.

`azure-pipeline.yaml`

```yaml
trigger: none

pool:
  vmImage: 'ubuntu-latest'

stages:

- stage: Hello
  displayName: 'Second pipeline'
  jobs:
    - job: Greeting
      displayName: 'Second pipeline'
      steps:
        - task: Bash@3
          inputs:
            targetType: 'inline'
            script: |
              echo "This is the second pipeline execution"

              sleep 30
```

## Create Pipelines

Navigate to your Azure DevOps organization and create a new repository containing both the [main](#main-branch) and [secondbranch](#secondbranch-branch) branches.

![Create Repository](useful-tools/images/trigger-second-pipeline/create-repo.png)

### Create the Main Pipeline

Go to `Pipelines`, click `Create Pipeline`, choose `Azure Repos Git`, select the repository, choose `Existing Azure Pipelines YAML file`, then select the branch and YAML file and save.

![Select Repository](useful-tools/images/trigger-second-pipeline/select-repo.png)

![Select yaml file](useful-tools/images/trigger-second-pipeline/existing-pipeline.png)

![Select branch and yaml file](useful-tools/images/trigger-second-pipeline/select-yaml-file.png)

![Save pipeline](useful-tools/images/trigger-second-pipeline/save-pipeline.png)

### Create the Second Pipeline

Follow the same steps as the main pipeline, but select the `secondbranch` branch and the corresponding YAML file.

![Create second pipeline](useful-tools/images/trigger-second-pipeline/second-pipeline.png)

### Configuring Pipeline Permissions

You must enable the `Queue builds` permission for each pipeline to allow them to trigger each other. Navigate to each pipeline, click `Manage security`, as shown below.

![Manage security pipeline](useful-tools/images/trigger-second-pipeline/manage-security-pipelines.png)

Look for `Queue builds` and set it to `Allow`.

![Enable Queue builds option](useful-tools/images/trigger-second-pipeline/enable-queue-builds.png)

### Parallel Executions

This setup requires at least two parallel job slots. To verify, navigate to `Project Settings` > `Parallel jobs`. You should see a configuration like this.

![Parallel jobs](useful-tools/images/trigger-second-pipeline/parallel-jobs.png)

### Trigger and Monitor Pipeline Execution

With all pipelines configured, run the main pipeline to validate that everything works as expected.

![Run Test pipeline](useful-tools/images/trigger-second-pipeline/run-pipeline.png)

Open the main pipeline execution details.

![Test Pipeline details](useful-tools/images/trigger-second-pipeline/test-pipeline-running.png)

You can see the pipeline triggering the second pipeline and polling its status every 30 seconds. When the status shows `succeeded`, the execution finished successfully.

Check the secondary pipeline execution details.

![Second Pipeline details](useful-tools/images/trigger-second-pipeline/second-pipeline-result.png)

This confirms that the configuration is correct and working as expected.

## Conclusions

* **Multi-stage deployments**: Separate infrastructure provisioning from application deployment by triggering sequential pipelines.
* **Microservices workflows**: Ensure services are deployed in dependency order, with later services only starting after earlier dependencies are ready.
* **Testing and validation**: Run independent test suites in separate pipelines and ensure the main pipeline only succeeds when all tests pass.
* **Environment-specific pipelines**: Separate build, staging, and production deployments into distinct pipelines that must execute sequentially.
* **Template reusability**: Use a dedicated template to trigger any pipeline on any branch, making it adaptable to multiple scenarios.
* **Configurable parameters**: Keep pipeline names, branches, and polling intervals as parameters for flexibility across different teams and projects.
