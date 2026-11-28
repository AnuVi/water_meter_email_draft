[Read: How it all started?](https://github.com/AnuVi/water_meter_email_draft/blob/main/README_v1.md)

# Table of Contents / Sisukord

- [Purpose](#purpose)
  - [Process at the moment](#process-at-the-moment)
    - [Google Sheets](#google-sheets)
    - [GMail](#gmail)
  - [Tools](#tools)
  - [Script](#script)

- [Eesmärk](#eesmärk)
  - [Hetke versioon](#hetke-versioon)
  - [Tööriistad](#tööriistad)
  - [Script](#script-1)

# Purpose 
Each month begins with sending my water readings by email to the accountant of the housing cooperative.

I can't remeber when it was, but I was ready to unlearn my actions during submitting my metrics. 

## Process at the moment:
### Google Sheets
- Open _Google Sheets_. 

| Kpv / Date | Külm vesi algus / Cold water start | Külm vesi lõpp / Cold water end | Külma vee kulu / Cold water consumption | Soe vesi algus / Hot water start | Soe vesi lõpp / Hot water end | Sooja vee kulu / Hot water consumption |
|---|---|---|---|---|---|---|
  <img width="957" height="124" alt="image" src="https://github.com/user-attachments/assets/39bd0b91-615e-4329-8a4d-c39ae733c2bc" />

- **Click Uus rida/New Row** → A new row is created with the first day of the current month as the date. The previous month's final **readings are automatically carried over** as the starting readings for Külm/Cold and Sooja/Hot water water.
  <img width="952" height="118" alt="image" src="https://github.com/user-attachments/assets/ab52cde7-8894-4c79-a72f-ee2b43de3319" />
  

- **Enter the final readings** for Külm/Cold and Sooja/Hot water for this month. GSheets calculates.
  <img width="675" height="84" alt="image" src="https://github.com/user-attachments/assets/b1078a07-519b-47d4-8cff-53330d7228d6" />
    
- **Click the button E-posti mustand/Create Email Draft** → The corresponding email draft (sender's email address, recipient's email address, subject line, and body text) has been created in Gmail.





### GMail

- **Open _Gmail Drafts_**.

<img width="320" height="55" alt="image" src="https://github.com/user-attachments/assets/2481ee6f-5bd2-40d3-a4db-91464e1f30d9" />
<br><br>


  
- **Control the data.**
  
<img width="379" height="157" alt="image" src="https://github.com/user-attachments/assets/2c227384-68a0-4077-9912-3079cba8426d" />
<br><br>



- **Click Send-button.**


## Tools
- Google Sheets
- Gmail
- Google Apps Script
- ChatGPT free and unlogged version.

## Script
[Script_v2.js](https://github.com/AnuVi/water_meter_email_draft/blob/main/script_v2.js)


# Eesmärk
[Eelmise katsetuse edasiarendus](https://github.com/AnuVi/water_meter_email_draft/blob/main/README_v1.md#eesm%C3%A4rk-est).

## Hetke versioon:
- 📂 Avan Google Sheetsi:
    -🖱️ klõpsan Uus rida -> tekitatakse selle kuu 1. kuupäevaga rida,  kus olemas sooja ja külma vee algusnäidud, mis võetud eelmisest tabeli reast.
    - ✍ sisestan sooja ja külma vee lõppnäidud.
    - 🖱️ klõpsan E-posti mustand -> tekitatakse gmaili vastav mustand.
- 📧 Avan Gmaili mustandid  -> 🖱️klõpsan "Saada" -nuppu.

## Tööriistad
- Google Sheets
- Gmail
- Google Apps Script
- ChatGPT tasuta ja sisselogimata versioon. 

## Script
[Script_v2.js](https://github.com/AnuVi/water_meter_email_draft/blob/main/script_v2.js)


