## Assignment 5 Web analytics dashboard
 
#### CSV and papaParse
 
In this project, the CSV file is used to store structured data in rows and columns, similar to a spreadsheet. PapaParse is used to load and convert the CSV into a JavaScript array of objects, which makes the data easier to work with in the dashboard. The option dynamicTyping: true converts numeric values from strings into real numbers, and add a line code: download: true allows the file to be loaded correctly from the local server.

 
#### KPI calculation
 
I used the .reduce() method to calculate totals and averages from the dataset. This method loops through all rows and accumulates values such as total sessions, total revenue, and pageviews. I used it because it is efficient and allows me to aggregate data in a clean and readable way.

 
#### Chart types
 
I used a bar chart to compare either sessions or revenue across different traffic sources, which makes it easy to see which source performs better. I used a doughnut chart to show the share of total revenue by each source, helping visualize proportions clearly. I used a line chart to display how sessions change over time, which helps identify trends across the six months.

 
#### Real-world reflection
 
From this data, I can see that some traffic sources perform better than others in terms of sessions and revenue. Organic and Paid traffic usually contribute the most, while Social or Referral may have lower performance. This dashboard helps a news editor quickly understand where traffic is coming from and make better decisions about marketing and content strategy.