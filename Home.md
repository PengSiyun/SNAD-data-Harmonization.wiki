Welcome to the SNAD-data-Harmonization wiki!

# FOCAL participant:

1.	Pilotmatch data (contain pilot+R01 data) is R01 harmonized with pilot, meaning only Health/Important matters 
2.	R01raw data (contain only R01 data) is all name generators of R01 without pilot (not recommend for use). 
3.	R01match data (contain only R01 data) is matched name generators of ENSO and NC (workdays and weekend ties generators were dropped at early of 2021) 
4.	I created a variable called "source" to tell it's pilot, ENSO, or NC.
5.	Consistent with previous data dump, I implemented exclusion criteria for SAND: MoCA<10 at first wave, age<45. If you want the full sample just let Peng know. (You may want to exclude people with Prion disease, FTD, and vascular dementia when using neuroimaging data due to different pathology from AD)
6.	Bridging capital (bridging) and cognitive reserve (reserve) variables are only calculated in the EGOAGG files. If you need them in LONG file, please merge it with EGOAGG using SUBID and date_snad. 
7.	diagnosis_iadc is date matched consensus cognition diagnosis from IADC; diagnosis_moca is cognition diagnosis derived from MoCA score, this is for outside recruit and people missing diagnosis_iadc. We recommend use diagnosis_iadc if possible, but diagnosis_moca may be preferred when your analytical sample has too many missing in diagnosis_iadc.

# INFORMANT report of FOCAL:

1.	Pilotmatch data (contain pilot+R01 data) is R01 harmonized with pilot, meaning only Health/Important matters
2.	R01raw data (contain only R01 data) is all name generators of R01 (ENSO+NC) without pilot (not recommend for use).
3.	ENSOmatch data (contain only R01 data) is matched name generators of ENSO and NC (Health/Important matters + anyone else + study partner).
4.	NCmatch data (contain only R01 data) is matched name generators of NC: workdays and weekends generators are dropped at early of 2021 (All name generators except workdays and weekends ties).
5.	I created a variable called "source" to tell it's pilot, ENSO, or NC.
6.	Since 2022/03/25 FOCAL and INFORMANT alters are in separate csv files rather than all together in one file.

# INFORMANT report of INFORMANT:

1.	R01match data is ENSO harmonized with NC (All name generators except workdays and weekends ties)
2.	R01raw data is all name generators of R01 (ENSO+NC) (not recommend for use).
3.	I created a variable called "source" to tell it's ENSO, or NC (pilot did not collect informant's report of informant).
4.	Since 2022/03/25 FOCAL and INFORMANT alters are in separate csv files rather than all together in one file.
5.	"SUBID_str" can tell whether there is change in INFORMANT.


# History of name generators change:
Note for FOCAL's interview: Pilot had 6 healh+importmant matters; ENSO added elastic ties generators; NC: workdays and weekends generators are dropped at early of 2021

Note for INFORMANT's interview about FOCAL: Pilot had 6 healh+importmant matters; ENSO added anyone else + study partner generators; NC added elastic ties generators, then workdays and weekends generators are dropped at early of 2021

Note for INFORMANT's interview about INFORMANT: Pilot not collected; ENSO added generators; NC: workdays and weekends generators are dropped since beginning of NC

# Frequently used variables:

Controls:
agesnad (Age), white (Race), female (Gender), edu (Education), gds15 (Depression)

Cognitive function:
moca_raw (MoCA), attention (Attention), speed (Processing speed), execfxn (Executive Function), epmem (Episodic Memory), language (Language), visual (Visual/spatial), reserve (cognitive reserve)

Network measures:
netsize (Network size), pkin (Proportion Kin), pcollege (Proportion college), mstrength (Mean tie strength), diverse (Network diversity), density (Network density), bridging (latent social bridging), bonding (latent social bonding)


# UDS versions (3 vs. 4):

1.	We use MoCA 7.0 before 2026 and MoCA 8.0 after xxxxxx
2. To compare MoCA across versions, use harmonized scores not raw scores.