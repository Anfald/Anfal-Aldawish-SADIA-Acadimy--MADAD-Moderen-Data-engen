
# Anfal-Aldawish-SDAIA-Acadimy--MADAD-Moderen-Data-engineer

**How to satrt this lab**  
## Setup • Start here each session

1.   Open Madad in Colab:https://colab.research.google.com/github/almiyead-rgb/madad-ae306-data-engineering-labs/blob/main/notebooks/Madad.ipynb#scrollTo=setup. 
 then select Copy to Drive to make your own working copy. 
  
2.   Select a CPU runtime. Run the two Setup cells once per session. Wait for Setup OK before starting Day 1. Spark and Delta install from the notebook;
3.  Run today's section and its check. Save the same notebook to Drive when prompted.


Notice: PySpark used for: Reads, filters and transforms records through It . Delta Lake Stores table data and a transaction log on storage. following image to show some clarifications.


## Repository Structure

```text
Copy of Anfal Aldawish-SADIA Acadimy- MADAD Moderen Data engee/
├── notebooks/                                                                         # Jupyter notebooks for exploration and analysis
│   └── Copy of Anfal Aldawish-SADIA Acadimy- MADAD Moderen Data engieer.ipynb         # Main feature engineering and analysis notebook
├── image/                   
│   ├── Day1.png
├── README.md                                                                           # Project documentation

```
    

# Project Overview:
Medad’s **order system** is a small mini-lakehouse that ingests order records from their source files, preserves their traceability, identifies valid events while filtering out faulty and duplicate records, and generates a reliable snapshot of each order’s status at a given point in time.

**Problem the project implmented to fix :**
The Organization team need to track orders from many Warehouse. So, the team need to make sure the tracking is accurate and showing event recored. The system will sends records such as: the order was created (CREATED), shipped (SHIPPED), delivered (DELIVERED).

Team will face Four Incoming Data Problems so system will fix them: 
Problem 1 — Duplicate events: The same event is sent twice, inflating activity counts if not deduplicated.
Problem 2 — Missing or unapproved values: Records lack an event ID or contain unapproved event types or warehouse codes.
Problem 3 — Late-arriving events: Events occur before 09:00 UTC but arrive after, introducing hindsight bias if included in the snapshot.
Problem 4 — Impossible meaning: Types look valid, but logic fails (e.g., DELIVERED before SHIPPED), requiring protection of the last known good output.

**How Madad Addresses Them**
- Preserves every raw arrival for auditability/traceability.
- Deduplicates into trusted events.
- Constructs point-in-time (as-of) snapshots using only data known before the decision cutoff.
- Applies blocking quality gates: if a rule fails, the last good Gold version remains served while only the affected day is rebuilt after correction.

**Benficiary of Medad System**
1- Order fulfilment team
2- Data and quality team
3- Analytics and modelling team

**Notice**
this project will do not train an AI model, build an interface, or deploy a production system.
 
one order-event Mini-Lakehouse over three days: 
**raw files → Delta Bronze → Silver → point-in-time Gold**.

**Part one "Delta Bronze":** 
Keep Raw data arrivals "keep as received" and compare ETL with ELT.
In this step the Main three problems will be solved : Arraive late, Repeat , miss a key

Medad System will use Lakehouse since it is hybrid of data warehouse and Data lakes. so we can Keeping raw data and building reliable queryable tables from it.

In Day one we need to make sure the **setup** is ready, for that make sure the follwing is setupped:

**PySpark** used for: Reads, filters and transforms records through It .
**Delta Lake** Stores table data and a transaction log on storage.
following image to show some clarification 


<img width="742" height="172" alt="Screenshot 2026-12-22 at 11 14 54 AM" src="https://github.com/user-attachments/assets/64b6cae7-b953-4ecf-8d5c-11a676f16074" />



**Part Two"  Silver":** 
VALIDATE AND BUILD , Apply quality rules, build Silver and publish point-in-time Gold
Main Risks in this phase are: 
- Repeat :can inflate event counts.
- A late arrival: can make the past look more complete than it actually was.

In Day two we worked on: Classify arrivals , build silver publish Gold, then test and validate the failure and recovery.
Expected result: 
Every raw arrival is accounted for: accepted, quarantined, or an exact replay.
       Silver has one valid event per event ID
       Gold has one row per eligible order and snapshot date, with no future information. event ID.
       A bad shipment sequence cannot overwrite the last good Gold version.
       
**Part Three "Gold":** 
STREAM AND VERIFY Ingest file drops, replay safely and reconcile results.

# main identifiers for this project:
   Synthetic Data: All input datasets used in this pipeline are synthetic, generated to simulate realistic e-commerce order lifecycles and warehouse scan events.

| identifiers   | meaning                                                        |
| ------------- | -------------                                                  |
| order_id      | One order may go through several events.                       |
| event_id      | The same event may be resent under a different arrival ID      |
| arrival_id    | it distinguishes each arrival from the others.                 |
| event_time    | When did the event happen The second                           |
| arrival_time  | When did it reach the system?                                  |
| event_type    | The event type could be: (CREATED) Or (SHIPPED) Or (DELIVERED) |
| warehouse     | warehouse code (N or S)                                        |





# Pipeline Architecture & Data Flow

<img width="553" height="535" alt="Screenshot 2026-12-22 at 8 21 14 PM" src="https://github.com/user-attachments/assets/b3316893-f7ca-41c2-b515-961ad0817bd3" />



# Reporting:
**Day 1:**  12 raw arrivals in Delta Bronze with the original payload and source file. 
 <img width="742" height="172" alt="Day one 1-2 POT" src="https://github.com/user-attachments/assets/147b3723-ce41-45f7-a666-aaaf33eb4047" />

 <img width="1399" height="657" alt="Day one 2-2 POT" src="https://github.com/user-attachments/assets/c1738add-aba7-43d2-aaae-056a84b9f261" />


**Day 2:** Valid Data warehouse are **N,S**  
           Valid event types: **CREATED , SHIPPED ,DELIVERED**

       Lab 2A | Apply the Contract and Build Silver** 12 raw with: 9 unique Silver , 2 Quarantine, 1 Exact replay 
   <img width="1399" height="657" alt="Day two 1-3 POT " src="https://github.com/user-attachments/assets/1f33a480-88c6-45fe-bd82-182814114abd" />

       Lab 2B | Publish Gold at 09:00 UTC** 5 Gold rows across the two snapshot dates.
   <img width="1399" height="657" alt="Day two 2-3 POT" src="https://github.com/user-attachments/assets/27558358-3186-4915-b7d6-25b3d184ba75" />

       Lab 2C | Break It on Purpose, Then Recover** Expected failure: delivery_before_shipment: O1
   <img width="1399" height="657" alt="Day two 3-3 POT" src="https://github.com/user-attachments/assets/783f803c-2a69-457b-b5cb-94d7005b1afa" />

       
**Day 3:**
<img width="1377" height="786" alt="Day three 1-3POT" src="https://github.com/user-attachments/assets/154ef8f2-aef6-485b-9aca-25f125f6e245" />
 <img width="1377" height="753" alt="Day three 2-3POT" src="https://github.com/user-attachments/assets/8d171ba6-e64e-47a4-b9d9-ddbc2b287c25" />




# National references:
https://github.com/SDAIAAcademy
[View the Madad Notebook](notebooks/Madad.ipynb)
https://github.com/almiyead-rgb/madad-ae306-data-engineering-labs
https://sdaiaacademy.github.io/ae-306/
