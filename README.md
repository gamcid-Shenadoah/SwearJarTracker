
# Swear Jar Tracker

## Project Description
The Swear Jar Tracker is a simple Python program that records swear incidents and keeps track of their corresponding fees and payments. It helps users organize records and monitor unpaid fees.

## Objectives
- Record swear incidents with their dates, profanity levels, and fees.
- Track payments and identify unpaid records.
- Calculate summaries and statistics from saved records.

## Features
1. **Add Record** – Add a new swear incident.
2. **View Records** – Display all recorded incidents.
3. **Edit Record** – Update an existing record.
4. **Delete Record** – Remove a record.
5. **Update Payment** – Enter the payment date or display "Not Paid Yet."
6. **View Statistics** – Calculate total records, total fees, paid fees, unpaid fees, and the most frequent profanity level.

## Information Recorded
Each record contains:
- Record ID
- Incident Date
- Profanity Level
- Fee
- Payment Date
- Payment Status

## Technologies Used
- Python
- JSON (for saving records)

## How to Run
1. Install Python on your computer.
2. Download or clone this repository.
3. Open the project folder.
4. Run the Python program:
python main.py

## Data Storage
The program uses a JSON file named `swear_jar.json` to save records. This allows previously entered records to remain available when the program is opened again.

## Payment Status
- **Paid** – A payment date has been entered.
- **Not Paid Yet** – No payment date has been entered.

## Project Status
Currently under development.

## Developer
Greg Andrew M Cid 
