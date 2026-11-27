BINCOM PRELIMINARY TEST - SOLUTION
Candidate: Majekodunmi Adeoba

WHAT IT DOES
A small web app (Python Flask + MySQL) with three pages:

1. Polling Unit Result (Question 1)
   Chained dropdowns: Local Government -> Ward -> Polling Unit.
   Shows the party scores for the selected polling unit.

2. LGA Total Result (Question 2)
   Select a Local Government to see the summed score per party across all
   its polling units. The sums are calculated from announced_pu_results
   (the announced_lga_results table is NOT used).

3. Enter New Result (Question 3)
   Choose an LGA and Ward, type a new polling unit name, enter a score for
   every party, and save. The new polling unit and all party scores are saved
   together (if anything fails, nothing is saved).

NOTES
- Results are linked through polling_unit.uniqueid (not polling_unit_id).
- party_abbreviation is CHAR(4), so LABOUR is stored as LABO, as in the
  existing data.

HOW TO RUN IT
1. Start MySQL (for example with XAMPP).
2. Create a database named bincomphptest and import bincom_test.sql into it.
3. Install Python 3, then run:
       pip install flask mysql-connector-python
4. Open app.py and check the DB settings near the top (default: host
   localhost, user root, empty password, database bincomphptest).
5. In the folder that contains app.py, run:
       python app.py
   (on Windows you can also use:  py app.py)
6. Open http://localhost:5000 in a browser.

FILES
- app.py            the whole application (Flask routes + the three pages)
- screenshots       each question working
