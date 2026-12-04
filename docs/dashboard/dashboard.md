# Dashboard

### Purpose 
Wazuh is able to collect, monitor, and display security events from Wazuh agents. Dashboards are a useful tool for an overview of how the environment is functioning. Management or administrative roles may want to view dashboards as a quick glance at the status of the environment, without getting into technical details.

### Objective  
The objective of this lab is to create an easy to read dashboard to visually represent the top 10 most frequently occurring security alerts detected within the environment. 

## Steps

### Sample Data
This environment is a new insistence on a home lab that does not have meaningful data collected. The sample data provided by Wazuh will provide a jump start to give useful data to turn into a dashboard. This sample data is provided through a download using the Wazuh dashboard. 

1. Open the Hamburger menu > Explore > Dashboards  
2. Click the text link, Install some sample data  

In order to display impactful security related information, choose from these three options that will give a variety of data.  

3. Choose to download 
    - Sample security information
    - Sample Malware Detection
    - Sample threat detection and response

  
### Create new dashboard  
With sample data loaded, it's possible to create a meaningful dashboard. Visualizations will be created that suit the data selected and that provide quantitative information at a glance. 
  

1. Find the Hamburger menu > Explore > Dashboards
2. Click Create new dashboard, Click Create new
3. In the New Visualization window select Pie
4. Popup says to Choose a data source, then click wazuh-alerts-*
5. Under Metrics section navigate to Aggregation then choose Count
6. Under Buckets section click Add then select Split slices
7. Under Aggregation choose Terms
8. Field rule.description 
    - (Choose hamburger menu > Explore > Discover to gather more options)
9. Under Size update to 10
10. Click Update to view changes
11. When satisfied with updates click Save 
12. Save Visualization Title: Top 10
13. Check Box already checked, Add to Dashboards after saving
14. Click Save and return

## Lessons Learned 📖  

This lab demonstrated how Wazuh can be used to create dashboards that are visual and informative. This demonstration stepped through the import of sample data, visualization as a pie chart, selection of a data source, and configuring the visualization to display the 10 most frequently occurring security alerts from the Wazuh alert index.

