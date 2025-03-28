Welcome to the Data-Sources-Scenario wiki!
approach you should take:
1. Go to websites and look at the data to be extracted. Determine which tool you’ll use to get
the data.
2. Build your web scraping script to get and transform this data.
3. Provision a Blob storage container on Azure and upload your extracted data as a Parquet file.
4. Provision a PostgreSQL database on Azure and upload your extracted data to it.
5. Automate this process and schedule it with GitHub Actions to run every Saturday and Sunday
until the end of the season.
6. Connect a Power BI service to your PostgreSQL database and do some Exploratory Data
Analysis (EDA).