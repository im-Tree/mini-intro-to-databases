## Connect SQLite
```{bash}
sqlite3 university_database.db
```
![db connection](/images/connect_db.png)  

  
## Perform Basic Analysis 
#### 1. Count the total number of records in the database.
```{bash}
SELECT COUNT(*) AS total_records FROM university_rankings;
```
result: There aer 1646 records in total.
#### 2. Check which years have data available
```{bash}
SELECT DISTINCT year FROM university_rankings;
```
result: 2012, 2013, 2014, 2015, 2024

#### 3. Calculate the average score per year
```{bash}
SELECT year, ROUND(AVG(score), 2) AS avg_score
FROM university_rankings
GROUP BY year
ORDER BY year;
```
result:  
2012|54.94   
2013|55.27   
2014|47.27   
2015|49.97   
2024|60.5   
  
#### 4. View the top 5 countries with the highest average scores
```{bsah}
SELECT country, ROUND(AVG(score), 2) AS avg_score
FROM university_rankings
GROUP BY country
HAVING COUNT(*) > 5
ORDER BY avg_score DESC
LIMIT 5;
```
result:   
Israel|53.47   
USA|53.12   
Switzerland|51.77   
United Kingdom|50.82   
Japan|48.8   
  
## CRUD Operations
### Create (Insert)
The ranking committee has decided to publish new results for a new university in 2014. Insert this university into the database.  
```{bash}
sqlite> .read insert_duke_tech.sql
```

**Result:**   
A new line was inserted into table university_ranking. The values in column institution, country, world_rank, score, year are Duke Tech, USA, 350, 60.5, 2024. And values in other columns are NULL.


  
### Read (Query)
A policy consultant has reached out to you with the following question. How many universities from Japan show up in the global top 200 in 2013?  

```{bash}
sqlite> .read sql/count_japan_top_200.sql
```  

**Result:** 6
  
### Update
The score for University of Oxford in 2014 was miscalculated. Increase its score by +1.2 points. Update the row to reflect this update.   

```{bash}
sqlite> .read sql/update_oxford_score.sql
```
  
**Result:** The score for University of Oxford in 2014 is updated to 98.71   
  
### Delete
After reviewing, the ranking committee decided that universities with a score below 45 in 2015 should not have been included in the published dataset. Clean up the records to reflect this.
  
```{bash}
sqlite> .read sql/delete_low_scores.sql
```

**Result:** Universities with a score below 45 in 2015 are deleted.
 

