## Relevant SDG Goals
* **SDG 3** - Good Health and Well-Being
* **SDG 6** - Clean Water and Sanitation - the system is designed to monitor borehole water safety=
* **SDG 9** - Industry, Innovation and Infrastructure
* **SDG 10** - Reduced Inequality
* **SDG 17** - Partnerships for the goals

## Relevant UNICEF principles for digital development

* **Understand the ecosystem** - we had regular meetings with Allen to discuss the setbacks and weaknesses with his initial infrastructure and to receive feedback on our proposed solutions. He informed us on the current water situation in Harare and we adjusted our solutions appropriately. We adapted to the infrastructure realities and explored system architecture options, particularly whether our device would function at the house or village level, and reporting mechanism alternatives, settling for a combination of SMS and a web interface. We explored the health and medical procedures currently used in Zimbabwe and were able to integrate our interface with DHIS2, Zimbabwe's health reporting system.  

* **Share, reuse and improve/Design with people** - We built off Allen's initial design, keeping many of the initial working design elements but making changes to the parts that hadn't worked efficiently in first deployment and interacting with him throughout for feedback. We have produced fully open source code, including all libraries involved (XGBoost/m2cgen), and prepared the github for handover to Allen's team or future GM2 project teams.

* **Design for inclusion** - SMS reports lower barriers for reporting, with no requirement for a smartphone or strong connection.

* **Establish people first data practices** - we specifically work with community and health worker derived data, keeping it anonymous to avoid privacy issues.

* **Anticipate and mitigate harm** - we have tried to reduce false negatives through a low weighted safety reading, as absence of reports does not equal safe water. However in order to prevent this, care will have to be taken when selecting the threshold in the next steps of the project.

* **Use evidence to improve outcomes** - the XGBoost model is designed to improve as more data arrives and confidence intervals are directly paired to degree of evidence. the XGBoost method has in-built performance metrics for a user to easily understand. Further steps will involve matching symptoms to diseases and potentially some lab based labelling to improve evidence reliability for initial training.

* **Clear, open and transparent practices** - we used an open source repo, regularly met with supervisors and co-designers (Allen Chafa) and documented all decision making. We wrote a clear AI Declaration and used transparent logic for work, including confidence tiers, that could be easily altered or built off.
