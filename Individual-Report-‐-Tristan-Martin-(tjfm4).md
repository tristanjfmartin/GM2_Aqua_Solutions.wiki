# Individual Report
### Tristan Martin (tjfm4)

---

Over the course of the four weeks, Aidan and I grew into excellent collaborators. While our research of the problem context overlapped at first, our later work was split evenly between two domains; UI/data pipeline and XGBoost/labelling logic. I took the lead for the development of the UI and the data pipeline it was responsible for consolidating and managing. Paired with Aidan's works, these developments form the building blocks for the construction of a data management platform that must be paired with a microcontroller sensor array to collect water quality measurements. At the end of this Wiki, you will find an outline of areas for expansion and the next steps I recommend for my portion of the project. Once again, while we both specialised in a portion of the project, all of our decisions were made in conjunction, often by reviewing the work of the other to provide feedback and improvements. 

---

## Overview: 
While the technical work conducted over the last four weeks is important for the Aqua Solutions project going forward, our work primarily consisted of a feasibility study. We found that it was currently impossible to apply ML techniques to publicly available data in order to control Mr.Chafa's original chlorine dosing system. As such, we pivoted away from this design and chose to explore ways that we might be able to collect appropriate data so that us (or others) could apply modern ML approaches to the issue of water quality in developing countries. Much of our research involved exploring and understanding local infrastructure to ensure that our proposed solution was compatible with the design context. We made decisions between 2G and LoRa, between community and household based approaches, and weighed other tradeoffs through research and consultation with Mr.Chafa. For the time being, the demos created are primarily a way of communicating our ideas, acquiring feedback, and refining our proposal and are not yet fully functional systems. overall, the data collection pipeline we designed can be summarised as follows: 

<img width="880" height="315" alt="Screenshot 2026-06-11 at 9 11 47 AM" src="https://github.com/user-attachments/assets/88940a6f-d43b-4f15-8a32-bb73eabbefb7" />

Our sensor node takes continuous measurements at regular intervals. The exact interval will depend on storage and sensor protection considerations, but 15 minutes is an appropriate estimate. The two inputs to this continuously-monitoring system are medical reports and SMS reports. These notify our pipeline of an illness and initialise the labeling logic to output structured datasets. The hope is that these datasets can then be used to train ML algorithms for controlling Mr.Chafa's original purification system. 

---

## Brief Dataset Evaluation: 
While Aidan led the dataset evaluation, I was responsible for identifying datasets for training. I also conducted a review of his initial findings, discovering that the use of seasonal/weather indicators (e.g. the date) proved to be a useful indicator for contamination. While the data was clearly flawed, Aidan later showed that the XGBoost algorithm outperformed other ML algorithms. We hypothesised that with an adequate dataset, the algorithm could prove to be a robust predictor of water quality. 

## 1st Demo: 
**Government Dashboard:**
<img width="880" height="380" alt="image" src="https://github.com/user-attachments/assets/4158ff1c-a6cd-4e46-bff4-1bfdf820b0dd" />
**Medical Dashboard:**
<img width="880" height="313" alt="image" src="https://github.com/user-attachments/assets/eec7f260-233c-484d-99c0-6f78ea510210" />

### Documentation and Description
- The first webpage (presented during the second in-class presentation) was designed using HTML. 
- **Templates:** Structural components of the webpages (e.g. the band at the top of the page) are under [App/backend/templates/_base.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/_base.html). This also includes text at the top of the page stating that the translated text (into Shona or Ndebele) is not verified and a disclaimer that this service does not detect cholera, but infers it from a series of measurements. Under [App/backend/templates/login.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/login.html), you can find the login flow. The user is sent to their ROLE_HOME based on the login used (e.g. official.jones is sent to the government dashboard). 
- **Authorization:** Usernames and passwords for the 1st demo are written in [App/backend/app.py](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/app.py). These are not meant to be used upon actual product deployment. 
- **Government Dashboard:** Under [App/backend/templates/dashboard.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/dashboard.html), you will find the structural document for the government dashboard. This includes six sensor columns (pH, turbidity NTU, temperature, chlorine, ORP, UV) and a rainfall value. There is a also a "neighborhood" selector for the stations and an add station button. On the right-hand side of the dashboard lie the medical reports that have been submitted. These can be clicked on to access their details. The page auto-refreshes every 30 seconds. 
- **Medical Portal:** Under [App/backend/templates/medical_report.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/medical_report.html), the code for the medical side of the webpage is presented. There is a "File a Report" tab which, when filled out, triggers label generation. The labeled dataset is then a part of the report seen on the government dashbaord. There is also a map of Harare with existing boreholes and a history of submitted reports. These lie under [App/backend/templates/medical_history.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/medical_history.html). Each dot represents a borehole with opacity/size weighted by the number of reports at that location. 
- **Reporting**: Both [App/backend/templates/dahsboard_report_detail.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/dashboard_report_detail.html) and [App/backend/templates/medical_report_detail.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/medical_report_detail.html) generate labelled-readings.csv. This is how the datasets for training an XGBoost model can be compiled. 
- **Language:** [App/backend/language.py](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/language.py) is the Python script for the language translation between English, Shona, and Ndbele. [App/backend/templates/_lang_picker.html](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/backend/templates/_lang_picker.html) provides the language selection option on the actual webpage. 
- **Map:** The medical dashboard features a map of previous reports, built using OpenStreetMap tiles. This requires an internet connection and would thus fail on it own in certain remote areas. Within the city of Harare, our primary focus, internet connection is relatively reliable.

--- 

## DHIS2 Webpage
While conducting further research on the use of digital tools for healthcare in Zimbabwe, I discovered the DHIS2 open-source software developed by Microsoft. With many case studies documented across Africa (and particularly one related to COVID-19 in Zimbabwe), it became evident that this tool was nearly-perfectly suited to our design specification. Microsoft provides a series of "Apps" in DHIS2 that can be used to configure a webpage in order to manage data. Particularly, I used the "Maintenance", "Map", "Data Visualisation", and "User" apps to put together the dashboard. Below, the global map depicts the locations of documented case studies for DHIS2 software. 
<img width="880" height="450" alt="image" src="https://github.com/user-attachments/assets/6951d354-ad40-4237-b28b-4bf53c5c5284" />

**Goverment Dashboard:**
<img width="880" height="326" alt="image" src="https://github.com/user-attachments/assets/ba2532a8-0a59-43ed-acf8-705e2a3d5392" />
**Medical Dashboard:**
<img width="880" height="338" alt="image" src="https://github.com/user-attachments/assets/a9dbdf0b-e96f-472a-80e9-17c227d891ef" />


The DHIS2 webpage I generated consists of two primary parts: (1) the DHIS2 server and the code representing the configuration decisions I made and (2) a Python dataset pipeline that simulates sensor data, calls the labelling logic, and returns .csv files containing ready-to-go datasets. While not necessary as the DHIS2 interface is fairly straightforward, it may be good for future users to take a course on navigating and setting up the DHIS2 webpage as the relationships between various Apps and the data they map can be quite intricate. 

### Setup
In order to set up the DHIS2 demo on your own computer, follow these steps. Docker needs to be open on your computer for step 2 to work. 
1. Get the repo. In your terminal, run the following: 

git clone git@github.com:tristanjfmartin/GM2_Aqua_Solutions.git

cd GM2_Aqua_Solutions/App/dhis2

2. Start DHIS2. 

docker compose up -d

3. The demo may take a minute to load so be patient before troubleshooting. 
4. Pull up the demo. Go to http://localhost:8080. Use the login admin, district. 

### Documentation and Description
- **Access:** The admin login is admin, district. Not every user has the ability to edit and change the page, but the admin user allows this to occur. To access the demo, the user must run the "Docker" application.
- **UI:** Changes to the data variables, pipeline, and visualisations were done directly on the DHIS2 dashboard, which then converts these changes to JSON files in the repository. [App/dhis2/metadata/program_illness.json](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/metadata/program_illness.json) contains the "Community Illness Reports" event program. This is essentially the medical form, containing "Case Count", "Onset Date", and 18 symptoms set as boolean checkboxes. [App/dhis2/metadata/program_water.json](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/metadata/program_water.json) includes the "Water Quality Summary" event program. Unfortunately, I was unable to figure out how to get fake sensor data to appear in the DHIS2 dashboard. This may require a new backend system. [App/dhis2/metadata/users_roles.json](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/metadata/users_roles.json) defines the VHW user role, giving them access to the medical report form for the clinic/borehole/region they are assigned to. [App/dhis2/metadata/org_units.json](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/metadata/org_units.json) includes the organisation units. These are the regional levels going from Zimbabwe as a whole all the way down to neighborhoods in Harare. 
- **Dataset Pipeline:** The dataset generation and output pipeline is defined using Python files. [App/dhis2/etl/reports.py](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/etl/reports.py) contains a fetch_report_events() function which pulls events (i.e. medical reports) from the DHIS2 API. report_event_to_row() converts the data for each event to a row, deriving the station name from the organisation unit code, and setting each boolean symptom checkbox to a 0 or 1. [App/dhis2/etl/simulate.py](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/etl/simulate.py) renders synthetic data four our sensor array and rainfall. [App/dhis2/etl/build.py](https://github.com/tristanjfmartin/GM2_Aqua_Solutions/blob/main/App/dhis2/etl/build.py) puts together the .csv medical report concatenation, one for each row. It also sets up the water quality measurement dataset, flagging each as safe or unsafe. 

---

## Next Steps: 
- **Consolidation:** While much of the design's functionality was transferred to the DHIS2 prototype from the Railway-hosted webpage, not all of it was. Additionally, some of Aidan's work which came later (e.g. the labelling logic) was also included in the DHIS2 version, but not the previous demo. Another really important issue is that the water quality measurements cannot be directly reported in the DHIS2 webpage, and would need to be stored elsewhere and then paired with the health data for labelling. As such, depending on whether you want to build your own website or use the DHIS2 infrastructure (which I recommend due to its proven compatibility with Zimbabwe's digital healthcare system), you must consolidate some of these discrepancies before moving on to the next steps. 
- **Microcontroller:** I think the next big step would be to collaborate with Mr.Chafa in order to develop a new version of his microcontroller. We had proposed some sensor changes which need to be implemented. A mechanics or electrical-focused team could work on this. One area to focus on would be the protection of the sensors from excess exposure to the water as this leads to drift and degradation in sensor performance. 
- **Cleaning:** On the software side, you may also want to consider how to clean the datasets. Can we pre-label the data where we notice sensor drift? The goal is for these datasets to be additive and for them to be easily trained on without much data engineering required. This will hopefully reduce the barrier to access and open up this opportunity to a variety of entrepreneurial minds. 
- **SMS:** While the SMS functionality worked well on the website we designed, I struggled to get it to work for the DHIS2 webpage. This would be an important next step too. 
- **Rainfall:** Finally, we want to use rainfall as a training parameter. This is likely possible through a public service API but the pipeline would need to be wired up. 
- **Collaboration:** Above all, it is important that future groups collaborate closely with Mr.Chafa and attempt to get direct feedback from users. While Mr.Chafa had mentioned the opportunity to speak to industry connections, this never came to fruition, although it would have been a useful way of refining our design and concept. 

## Conclusion
Over the course of the four weeks, we collaborated as a pair, with our supervisors, and our partner (Mr.Chafa) to conduct a feasibility study of the use of ML techniques in controling a water purification system. We found that such an approach, although promising in an early evaluation of the XGBoost algorithm, would prove ineffective without highly specific data tuned to the particular issue of borehole contamination. As such, we endeavoured to produce a system architecture for the collection of data pairing water quality measurements with health outcomes in order to determine when sources have been contaminated. Ultimately, we developed a prototype of a webpage for two of our users (government officials and healthcare workers) and structured the XGBoost algorithm for training as soon as data collection begins. Our hope is that this modular setup will form a foundational block in a greater system to mitigate water contamination in Harare, but also provide sufficient flexibility to generalise to new locations and sources to tackle water quality concerns across the planet. 