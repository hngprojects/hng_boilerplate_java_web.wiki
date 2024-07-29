as


# This guide walks you through the process of setting up alerts in Grafana for instance disk space alert.

## Steps

### 1. Access Alerting

Log in to your Grafana dashboard and navigate to the Alerting section.

![image](https://github.com/user-attachments/assets/9bc9e7cb-c111-45dc-acbe-6e5dde7eea1a)

### 2. Open Alert Rules

Click on "Alert rules" to access the alert configuration area.

![image](https://github.com/user-attachments/assets/f2162af1-6043-48e7-b170-641df58d735f)

### 3. Create a New Alert Rule

Click on "Add new alert rule" to begin setting up your disk space alert.

![image](https://github.com/user-attachments/assets/79151544-d16f-4ec6-ad02-b02b1a1d2007)

### 4. Switch to Code View

In the upper right corner, switch to the "Code" view for more detailed configuration options.

![image](https://github.com/user-attachments/assets/5aafdfeb-a2a6-45a8-8d52-ef7d452a33f2)

### 5. Enter the Query

Use the following PromQL query to monitor disk space usage:

`max(100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)) by (instance)`

![image](https://github.com/user-attachments/assets/127a0c6a-bd59-4f5e-bcb0-105c8416afea)

### 6. Review Query Results

This query returns the percentage of disk space used by each instance. You should see results for different instances in your environment.

![image](https://github.com/user-attachments/assets/c439c1a9-e7d1-45ec-9a3a-6872854121ac)

### 7. Set Alert Threshold

Specify the disk space usage percentage at which you want to receive an alert.

![image](https://github.com/user-attachments/assets/7eddd608-5f3b-43ba-85a6-56021066d864)

### 8. Save and Configure Notifications

Save the rule and set up the contact point where you would like to receive notifications for alerts (e.g., Email, Discord, etc.).

## Note

Adjust the threshold percentage based on your specific needs and infrastructure requirements.

