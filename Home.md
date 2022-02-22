Welcome to the SNAD-data-Harmonization wiki!

# FOCAL participant:

1.	Pilotmatch data is R01 harmonized with pilot, meaning only Health/Important matters
2.	R01raw data is all name generators of R01 without pilot (not recommend for use). 
3.	R01match data is matched name generators of ENSO and NC (workdays and weekend ties generators were dropped at early of 2021).
4.	I created a variable called "source" to tell it's pilot, ENSO, or NC.
5.	Consistent with previous data dump, I implemented exclusion criteria for SAND: MoCA<10, age<45, Prion disease, and bipolar. If you want the full sample just let me know.
6.	Mail-in packet from IADRC is collected by SNAD for DCed&new recruits. Because of name inconsistency, you are likely to have 2 variables for the same measure. Please remember to pull the 2 variables together to reduce missing. Since we don't usually use mail-in packet (high missing rate), I believe this is a low priority. But I will harmonize this in the future.
7.	Marital status was collected by IADC before R01. IADC update the demo with most recent marital status in its cross-sectional data (So it is only accurate for the most recent IADC wave).
8.	Bridging capital (bridging) and cognitive reserve (reserve) variables are only calculated in the EGOAGG files. If you need them in LONG file, please merge it with EGOAGG using SUBID and date_snad. 
9.	diagnosis_iadc is date matched consensus cognition diagnosis from IADC; diagnosis_moca is cognition diagnosis derived from MoCA score, this is for outside recruit and people missing diagnosis_iadc. We recommend use diagnosis_iadc if possible, but diagnosis_moca may be preferred when your analytical sample has too many missing in diagnosis_iadc.

# INFORMANT report of FOCAL:

1.	Pilotmatch data is R01 harmonized with pilot, meaning only Health/Important matters
2.	R01raw data is all name generators of R01 (ENSO+NC) without pilot (not recommend for use).
3.	ENSOmatch data is matched name generators of ENSO and NC (Health/Important matters + anyone else + study partner).
4.	NCmatch data is matched name generators of NC: workdays and weekends generators are dropped at early of 2021 (All name generators except workdays and weekends ties).
4.	I created a variable called "source" to tell it's pilot, ENSO, or NC.

# INFORMANT report of INFORMANT:

1.	R01match data is ENSO harmonized with NC (All name generators except workdays and weekends ties)
2.	R01raw data is all name generators of R01 (ENSO+NC) (not recommend for use).
3.	I created a variable called "source" to tell it's ENSO, or NC (pilot did not collect informant's report of informant).

# History of name generators change:
Note for FOCAL's interview: Pilot had 6 healh+importmant matters; ENSO added elastic ties generators; NC: workdays and weekends generators are dropped at early of 2021

Note for INFORMANT's interview about FOCAL: Pilot had 6 healh+importmant matters; ENSO added anyone else + study partner generators; NC added elastic ties generators, then workdays and weekends generators are dropped at early of 2021

Note for INFORMANT's interview about INFORMANT: Pilot not collected; ENSO added generators; NC: workdays and weekends generators are dropped since beginning of NC


