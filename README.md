<img width="742" height="172" alt="Screenshot 2026-12-22 at 11 14 54 AM" src="https://github.com/user-attachments/assets/64b6cae7-b953-4ecf-8d5c-11a676f16074" />Copy of Anfal Aldawish-SADIA Acadimy- MADAD Moderen Data engen.ipynb/Madad.ipynb.
# Anfal-Aldawish-SDAIA-Acadimy--MADAD-Moderen-Data-engineer
[View the Madad Notebook](notebooks/Madad.ipynb)

# Project Overview:
Medad "order system" is a small Mini-Lakehouse that receives order records from their original files, stores them in a way that keeps them traceable, separates valid events from faulty and duplicate records, and then produces a reliable snapshot of each order’s status at a specific time.

one order-event Mini-Lakehouse over three days: 
**raw files → Delta Bronze → Silver → point-in-time Gold**.

**Part one "Delta Bronze":** 
Keep Raw data arrivals "keep as received" and compare ETL with ELT.
In this step the Main three problems will be solved : Arraive late, Repeat , miss a key

Medad System will use Lakehouse since it is hybrid of data warehouse and Data lakes. so we can Keeping raw data and building reliable queryable tables from it.

In Day one we need to make sure the **setup** is ready, for that make sure the follwing is setupped :
**PySpark** used for: Reads, filters and transforms records through It .
**Delta Lake** Stores table data and a transaction log on storage.
![Compute Does the Work. Storage Keeps the Data. ](Anfal-Aldawish-SADIA-Acadimy--MADAD-Moderen-Data-engen/Day 1.png)

////add images// 


**Part Two"  Silver":** 
VALIDATE AND BUILD , Apply quality rules, build Silver and publish point-in-time Gold

**Part Three "Gold":** 
STREAM AND VERIFY Ingest file drops, replay safely and reconcile results.



# Explain the difference between an order ID, event ID, and arrival ID. Distinguish when an event happened from when it became available to the pipeline.

# Reporting:
Day 1: "add images" 
Day 2:
Day 3:




# National references:
https://github.com/SDAIAAcademy

