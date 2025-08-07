# ILM and Snapshot strategy for logs ingest in ELK stack

In this guide, you will learn how to configure an ILM (Index Lifecycle Management) and Snapshot strategy to ensure proper log rotation and free up disk space in your ELK stack. This will help you prevent the ELK stack from becoming blocked and reduce the heavy processes associated with log management.

**NOTE:** This guide assumes that, you already have an ELK stack running receiving logs from filebeat. Otherwise, you can go to [ELK configuration to get Kubernetes logs using Filebeat](https://github.com/juancamilocc/virtual_resources/wiki/elk-configuration-filebeat) and check how to initialize an ELK stack and send logs from filebeat correctly.

## Table of Content

- [General Diagram](#general-diagram)
- [Snapshot Configuration](#snapshot-configuration)
- [ILM Configuration](#ilm-configuration)
- [Restore a Snapshot](#restore-a-snapshot)
- [Delete restored logs](#delete-restored-logs)
- [Conclusion](#conclusion)

## General Diagram

![General Diagram](useful-tools/images/ilm-snapshot-elk/general-diagram.png)

## Snapshot configuration

### Associate S3 bucket as repository

Go to `Snapshot and Restore > Repositories`. There, we will associate an `S3` to save all snapshots.

Create a `S3`, as follows.

```bash
aws s3 mb s3://eks-logs-test-$(aws sts get-caller-identity --query "Account" --output text)
aws s3api put-bucket-versioning --bucket eks-logs-test-<YOUR_AWS_ID> --versioning-configuration Status=Enabled
```

Click on `Register repository`, provide it a name.

![Create repository](useful-tools/images/ilm-snapshot-elk/create-repository.png)

Configure it, as follows.

![Config repository](useful-tools/images/ilm-snapshot-elk/config-repository.png)

Click on `register` and validate its status connection.

![Verify repository](useful-tools/images/ilm-snapshot-elk/verify-repository.png)

### Create Snapshot policy

Go to `Snapshot and Restore > Policies > Create policy` and configure it, as follows.

![Config snapshot policy](useful-tools/images/ilm-snapshot-elk/config-snapshot-policy.png)
![Config snapshot policy](useful-tools/images/ilm-snapshot-elk/config-snapshot-policy2.png)
![Config snapshot policy](useful-tools/images/ilm-snapshot-elk/config-snapshot-policy3.png)

Save the policy. It will run daily at 00:30 and retain snapshots in the repository for 45 days.

**NOTE:** As noted above, we set `0 30 5 * * ?` due to the time zone. This may depend on your location.

## ILM configuration

### Index Lifecycle Policy

Go to `Index Lifecycle Policies` and search `logs@lifecycle`, click on it `Manage > Edit`.

![ILM policy](useful-tools/images/ilm-snapshot-elk/ilm-policy.png)

Configure it, as follows.

![Configure ILM](useful-tools/images/ilm-snapshot-elk/configure-ilm.png)
![Configure ILM](useful-tools/images/ilm-snapshot-elk/configure-ilm2.png)

Save the policy.

### Associate ILM policy to the Index template

Go to `Index Management > Index Templates`, search `logs`, click on it `Manage > Edit`.

![Configure Index Template](useful-tools/images/ilm-snapshot-elk/configure-index-template.png)

Navigate until `Index settings` and set the following code.

```json
{
  "index": {
    "lifecycle": {
      "name": "logs@lifecycle"
    }
  }
}
```

![Configure Index Template](useful-tools/images/ilm-snapshot-elk/configure-index-template2.png)

With the above configuration, we retain 'hot' logs (fewer than 15 days old) on the ELK instance to maintain free disk space and prevent blocks.

Logs older than 15 days are stored as snapshots in the S3 repository, and these logs have a retention period of 45 days.

## Restore a Snapshot

To restore a snapshot navigate to `Snapshot and Restore > Snapshots`, select the snapshot, identify the index and click on `Restore`, as shown below.

![Restore Logs from Snapshot](useful-tools/images/ilm-snapshot-elk/restore-snapshot.png)

Disable `All data streams and indices` and click on `Use index patterns` to filter an specific index, as example will use `.ds-logs-from-logstash-testing-2025.07.19-000003`. Enable `Rename data streams and indices`, for `Capture pattern` set `(.+)` and for `Replacement pattern` set `$1-restored-2025-07-19` and disable `Restore aliases`. As follows.

![Restore Logs from Snapshot](useful-tools/images/ilm-snapshot-elk/restore-snapshot2.png)
![Restore Logs from Snapshot](useful-tools/images/ilm-snapshot-elk/restore-snapshot3.png)
![Restore Logs from Snapshot](useful-tools/images/ilm-snapshot-elk/restore-snapshot4.png)

Finally click on `Restore snapshot`.

**NOTE:** We changed the name of the indexes to avoid losing the current logs

### Verify and visualization restore logs

Navigate to `Stack Management > Index Management`. There you will find the restored index, don't worry if it has not a size is due to the restore process take a time.

**NOTE:** This process can take a long time depending of the index size.

When the index was restored correctly, it will be showed, as follows.

![Restored index](useful-tools/images/ilm-snapshot-elk/restored-index.png)

We must disable its ILM policy, click on it, `Manage index` and delete it.

![Delete ILM policy to restored logs](useful-tools/images/ilm-snapshot-elk/delete-ilm-restored-logs.png)
![Delete ILM policy to restored logs](useful-tools/images/ilm-snapshot-elk/delete-ilm-restored-logs2.png)

To view them, go to `Stack Management > Data Views > Create data view`, click on `Show advanced settings` and enable `Allow hidden and system indices`, give it a name and index pattern `.ds-logs-from-logstash-testing-*.*.*-restored*`. This `Data View` will help us to view other future snapshot restores.

![Create Data View](useful-tools/images/ilm-snapshot-elk/create-dataview.png)

Click on `Save data view to Kibana`.

Now, go to “Discover” and select the “Data View” created earlier to view all records.

![Visualizate restored logs](useful-tools/images/ilm-snapshot-elk/restored-logs.png)

### Delete restored logs

To delete them, go to `Stack Management > Index Management > Index details`, search it by name, and click on delete.

![Delete restored logs](useful-tools/images/ilm-snapshot-elk/delete-restored-logs.png)

## Conclusion

Configuring an effective ILM and Snapshot strategy is crucial for maintaining a healthy and efficient ELK stack. This guide demonstrates how to automate the lifecycle of your logs, moving them from active storage to a more cost-effective S3 repository as they age. This not only ensures that you retain important data for your desired period but also prevents your primary storage from filling up, which could lead to system instability. By following these steps, you can optimize your log management processes, reduce operational overhead, and maintain control over your data, ensuring your ELK stack remains performant and reliable.
