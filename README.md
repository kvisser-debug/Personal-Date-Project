# Personal-Data-Project
This is a repository for my work during this project. 

• Motivation: This process was motivated by my desire to learn more about the contributing factors to success in professional cycling. Cycling is a sport that relies heavily on technological innovations to reduce aerodynamic drag. However, before aerodynamics were ever important, weight was considered the leading factor in performance. The goal of this research was to find out how much weight really plays a role in a rider's success. To find a conclusion, I came up with the following question to guide my research: How does rider weight affect a rider's chance of winning a given type of race? 


 • Data Process: The first step of the data process was to locate the most relevant and complete data to answer my guiding question. After examining a number of options, it was clear that Procyclingstats.com was the best option. The website contains hundreds of pages of data on Pro Cycling. The site gathers its data through a combination of: live race trackers, official race results, team websites, official organization websites, and social media. The data on this site specifically helps answer my leading question, as it is precisely the data my question calls for (weight, # of wins, race type, rider name). 

The race types are grouped into five categories: GC, Climber, Hills, One Day, TT, Sprint. In order to keep things clear and relevant, I elected to collect data for only the top 100 current riders (classified as such by how many points they have earned across each race type). The data was scraped from the site and placed into a spreadsheet.[ rider_data](https://docs.google.com/spreadsheets/d/11KIK0G4qRS766WXanX1g1ar-LWZ6mGiAYURX4YEXO2E/edit?usp=sharing)

Next, it was time to clean and process the data. The cleaning steps are as follows: 
Remove the column containing row counters (the counters did not match the row number or rider number and created confusion). 
Remove the rows containing no weight data. This was only one row: #47. (A rider with no listed weight has no use in making weight-related predictions)
Create a new column: BMI. This was in order to be able to perform analysis to get a more accurate real-world picture of weight's role, as height varies across riders. 
Here is the final Data Set: https://1drv.ms/x/c/bd396c93284a4a2a/IQBBAnHCL21fT53wVrhOACy1AWjVxlN8yqGI91HLVQniOlI

Here is my first Visualization <img width="1178" height="728" alt="image" src="https://github.com/user-attachments/assets/40fb01dc-7d2c-40e8-b639-68fb0cff67e3" />
This first visualization is a logarithmic based scatter plot. This plot shows 6 panels, one for each race type. Each panel has 99 dots, one per rider. The x-axis represents the rider's weight in kilograms. The y-axis is how many points that rider has in the given race type." The line shows the overall trend for each race type, and the shaded band shows how uncertain/certain that trend is.

Based on the tilt of each line we can measure the correlation between weight and points earned. Rather than using the raw data, the log was chosen to account for the skewing that a few strong outliers would have caused. 


Here is my second Visualization: <img width="1400" height="865" alt="Spearmans Corelation Visual 1" src="https://github.com/user-attachments/assets/9e3a4a61-f665-472d-9116-fffc1733477c" />
This second Visualization expands upon the scatterplots, by condensing each race type in one number. Each bar represents the correlation between weight and points in that given race type.

In order to create this chart I used Spearman's correlation. It  measures the consistency at which two variables move together in one direction. It is not concerned with how much they go up or down, but with how well they move together. The correlation assigns a number from -1 to +1, +1 being a perfect upward relationship, and -1 a perfect downward relationship. If 0 is assigned, then there is no consistent correlation.


This chart shows the strength of correlation between rider weight (KG) and points earned by race category. Based on this chart, we can see that there is: a strong correlation between lighter weight and Climber, a strong correlation between heavier weight and Sprinter, a moderate correlation between lighter weight and GC, and a week correlation between heavier weight and the remaining catagories (TT, One Day, Hills).
