# Cyclistic-Bike-Share-Analysis
Google Data Analytics Capstone Project

# Dashboard 

https://public.tableau.com/views/CyclisticBikeShareAnalysis_17981362589360/HowMembersandCasualRidersDiffer?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

Question-How do annual members and casual riders use Cyclistic bikes differently?

# What Was Used
- Data - 12 months of Chicago bike trips (Dec 2025 - Nov 2026)
- SQL(BigQuery) to combine, clean and analyze
- Python(Colab) to split one file that was too big
- Gzip for the rest (It was faster)
- Tableau Public for dashboard

# What I Did
- Uploaded 12 monthly files to BigQuery
- Combined them into one table
- Cleaned it by removing rides less than a minute, rides over a day long and rides before Dec 2025
- Compared Members vs Casual riders
- Built dashboard in Tableau

# What Was Found
- Casual riders rode longer 17min vs 11min
- Members rode more during weekdays while casual riders rode most on Saturdays
- Both riding groups dropped in winter but the drop was steeper for casual riders
- Navy Pier was the most popular station for riders to begin their trips
- Both groups preferred electric bikes

# Problems I Ran Into 
- Files over 100MB couldn't be uploaded. I split May in half with Python but learned that gzipping files was quicker so I used that for the other large months.
- January 2026 file was named 202501 which would mean it was a 2025 year file but checked the dates and found it was for 2026. So the file was named wrong but it was the correct data.
- I named March with a dash by mistake and broke queries. I needed to rename it.
- The ride_id was saved as an integer in October and November which stopped me from combining those months. Needed to change it to string for it to work.

All SQL Queries are in repo folder

Used Claude as a guide for debugging and feedback
