# Manage Dashboards in Kibana Using Spaces

In this guide, you will learn how to manage interactive dashboards in Kibana using spaces, ensuring granular permissions, logical separation, and effective log visualization.

![Spaces in Kibana](useful-tools/images/kibana-spaces/general-diagram.png)

## Space Configuration

### Create a Space

Log in to Kibana as an admin, navigate to `Stack Management > Spaces` and click on `Create space`, as follows.

![Create Space](useful-tools/images/kibana-spaces/create-space.png)

**NOTE:** Initially, we grant all permissions to the space, but these will be adjusted according to specific needs.

Switch to the new space by clicking on it, as follows.

![Change to the New Space](useful-tools/images/kibana-spaces/change-to-the-new-space.png)

## Dashboard Configuration

### Create a Visualize Library

To create a visualize library, go to `Analytics > Visualize Library > Create visualization` and select the `Lens` option.

![Create a Visualize Library](useful-tools/images/kibana-spaces/create-visualize-library.png)

### Create Data View

In the `Data view` options, select `Create a dataview`. Give it a name, set an `Index pattern` that matches your data stream, and save it by clicking `Save data view to Kibana`, as shown below.

![Create a Data View](useful-tools/images/kibana-spaces/create-dataview.png)
![Create a Data View](useful-tools/images/kibana-spaces/create-dataview2.png)

### Customizing a Visualize Library

In the filter bar, set `kubernetes.namespace : "your_namespace"`. For `Available fields`, add `kubernetes.container.name` by clicking on `+`.

![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library.png)

Next, click on `Bar` and change it to `Table`.

![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library2.png)

Click on `Rows` and adjust the `Number of values` as needed.

![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library3.png)
![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library4.png)

Under `Appearance`, change the name field, enable the `Directly filter on click` option and save your changes.

![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library5.png)
![Customize Visualize Library](useful-tools/images/kibana-spaces/customize-visualize-library6.png)

### Create a Search

Navigate to `Discover`, select the Data View you created, add the `message` field and filter by `kubernetes.namespace: "your_namespace"`, as follows.

![Create Search](useful-tools/images/kibana-spaces/create-search.png)

Save your search.

![Create Search](useful-tools/images/kibana-spaces/create-search2.png)

### Create Interactive Dashboards

Go to `Dashboards > Create a dashboard`. Click on `Add from library`, select `Containers from Testing`, adjust the table to fit the screen, and save it as `Namespace Testing Containers`.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard.png)
![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard2.png)

In another tab, create an additional dashboard and add the `Visualize Namespace Testing Logs` library, as shown below.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard3.png)

Click on `Add panel > Links > Add link`, set the link type to `Dashboard`, choose the `Namespace Testing Containers` dashboard, set the link text to `Return to Namespace Testing Containers`, and disable the other options.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard4.png)

Adjust the panel and save the dashboard as `Visualize Namespace Testing Containers`.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard5.png)

Return to the `Namespace Testing Containers` clicking on the panel. Click on the three-dot menu `Create drilldown > Go to Dashboard`, change the name for `Check logs`, in `Choose destination dashboard` set the another dashboard, disable `Use filters and query from origin dashboard` option and `Create drilldown`.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard6.png)
![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard7.png)

Now, when you click on a specific container, a `Check logs` option will appear, redirecting you to the another dashboard to visualize the logs.

![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard8.png)
![Create Interactive Dashboard](useful-tools/images/kibana-spaces/create-inte-dashboard9.png)

## Granular Permissions

### Create a Role

Navigate to `Stack Management > Security > Roles > Create role`, referencing the `logs-from-logstash-testing*` indexes with `read`, `view_index_metadata`, and `monitor` privileges, as shown below.

![Create Role](useful-tools/images/kibana-spaces/create-role.png)

In the `Aplication layer` enable the following permissions as read-only.

![Create Role](useful-tools/images/kibana-spaces/create-role2.png)
![Create Role](useful-tools/images/kibana-spaces/create-role3.png)

### Create a User

Create a user associated with the role you just created and `reporting_user`. Go to `Stack Management > Users > Create user`.

![Create User](useful-tools/images/kibana-spaces/create-user.png)

### Minimun Permissions for the Space

Navigate to `Stack Management > Spaces > Edit space` to assign the necessary permissions to your space and apply the changes.

![Minimum Permissions to the Space](useful-tools/images/kibana-spaces/min-permissions-space.png)

### Check Space with Minimum Permissions

Log out as admin and log in using the user created above. Verify that the user only has access to dashboards and the reporting option as a read-only viewer.

![Check Space](useful-tools/images/kibana-spaces/check-space.png)
![Check Space](useful-tools/images/kibana-spaces/check-space2.png)

## Conclusions

By leveraging Kibana Spaces, you can efficiently organize dashboards and visualizations, ensuring logical separation between environments or teams. Spaces, combined with granular roles and permissions, allow you to control access to sensitive data and dashboards, enhancing both security and usability. Interactive dashboards with drilldowns and links improve user experience, enabling seamless navigation and focused log analysis. This approach not only streamlines monitoring and troubleshooting but also supports compliance and operational best practices within your organization.
