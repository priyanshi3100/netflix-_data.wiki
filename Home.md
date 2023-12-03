Welcome to the netflix-_data cleaning through MYSQL 
 Netflix is a popular streaming service that offers a vast catalog of movies, TV shows, and original contents. . While I was checking your data set I found that many blank cells. Director-2634,Cast-825,Country-831,Date-10,Rating-4 and Duration-3 total-4307 out of 8807.  The data consist of contents added to Netflix from 2008 to 2021. The oldest content is as old as 1925 and the newest as 2021. This dataset will be cleaned with PostgreSQL and visualized with Tableau. The purpose of this dataset is to test my data cleaning and visualization skills. 
* The Cleaned data found here (https://www.kaggle.com/datasets/ariyoomotade/netflix-data-cleaning-analysis-and-visualization) (*in this data we using excel to remove blank cell only )
* the original data would be found here  (https://www.kaggle.com/datasets/shivamb/netflix-shows/discussion/393259)

after cleaning the data, import the data in MySQL for cleaning and analysis the data 
#Data Cleaning
We are going to:

Treat the Nulls
Treat the duplicates
Populate missing rows
Drop unneeded columns
Split columns


Extra steps and more explanation on the process will be explained through the query below there: 

*view dataset* 
select * from netflix.netflix;

1. The show_id column is the unique id for the dataset, therefore we are going to check for duplicates

SELECT show_id, COUNT(*)                                                                                                                                                                            
FROM netflix.netflix 
GROUP BY show_id                                                                                                                                                                                            
ORDER BY show_id DESC;

--No duplicates

   



