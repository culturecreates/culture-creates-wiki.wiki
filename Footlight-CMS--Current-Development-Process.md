# <a name="_54fguftmmxdp"></a>**Introduction**

This is a brief overview of current CMS development processes. It covers management of sprint board cards, development pipelines (e.g., CI/CD, unit testing), ETL pipelines, and other workflows. Relevant workflow diagrams are included for clarity, providing a concise reference for understanding our CMS development practices.
# <a name="_wwg38tdbx1st"></a>**Development process**
## <a name="_vgaewas43nb2"></a>**Overview**
The development process is managed through a sprint board on GitHub, comprising columns for different stages of task progression: "No Status," "To Do," "In Progress," "In Review," and "Done".
## <a name="_p9ntkbxr7l6v"></a>**Steps**

**Ticket Creation:** 

- Tickets are created in the "No Status" section.
- If an estimation is required, the ticket is assigned to the relevant developer with the label “estimate needed” and moved to the "To Do" column.

**Estimation and Assignment:**

- Assigned developer(s) provides an estimate for the ticket and moves it back to the "No Status" section, assigning it to the person who created it.
- The product owner/someone needs to add the label “to be scheduled” to the ticket  and assign it to the product owner.
- Product owner removes the  “to be scheduled” label and moves  the ticket to “To do” during a sprint planning meeting with the product owner and the team lead. Ideally, a milestone and a priority(High, Low or Medium) should be added before moving it to "To Do". A developer is assigned to the ticket for development ownership.



**Development:**

- The ticket is moved to the "In Progress" column and worked on by the assigned developer.
- After the completion of development, the ticket is assigned to a fellow developer for a peer review. 
- The peer review is conducted to verify that the acceptance criteria of the ticket are met before it is forwarded to QA. Although this step may not be necessary for all tickets, performing a peer review for every new feature is advisable.
- If the acceptance criteria are not met, the ticket is assigned back to the developer. 

**Quality Assurance (QA):**

- Once development is complete, the ticket is moved to the "In Review" section and assigned to a member of the QA team.
- The QA team reviews the ticket. If changes are needed, it is assigned back to the developer and moved to "To Do" with appropriate comments.
- If the ticket meets the requirements, it is labeled "to be deployed" and assigned to the team lead.

**Deployment and Closure:**

- Team lead deploys updates to the code.
- After successful deployment, an email is sent to the internal stakeholders and,  the ticket is closed and moved to "Done".
## <a name="_hg0eg4kx175d"></a>**Workflow Diagram**

<img src="https://github.com/culturecreates/culture-creates-wiki/assets/132546883/302f9df8-ea78-447a-932d-c184c0b99817" alt="development-process-workflow" width="800px">

 

# <a name="_ut3eo22sdrjm"></a>**Development Pipelines**
## <a name="_77fxg871r2ym"></a>**Overview**

The Footlight-CMS development process involves the management of two key services: Footlight-admin-api and Footlight-open-api. These services follow specific development pipelines, each with distinct branch management strategies and CI/CD workflows.
## <a name="_9ml582ory87u"></a>**Footlight-admin-api:**

**Branch Management:**

- **Develop Branch**: Deploys to the staging server.
- **Main Branch**: Deploys to the production server.

**CI/CD Workflow:**

**Develop Branch:**

1. Workflow Name: CI CD footlight-admin-api-develop

Actions: Deployment to staging server triggered on push to develop branch.

**Main Branch:**

1. Workflow Name: Run tests footlight-admin-api-master

Actions: Run unit tests.

1. Workflow Name: CI CD footlight-admin-api-master

Actions: Deployment to production server if unit tests pass.

## <a name="_6dqzp161jequ"></a>**Footlight-open-api:**

**Branch Management:**

- **Develop branch**: Deploys to the staging server.
- **Main branch**: Deploys to the production server.


**CI/CD Workflow:**

**Develop Branch:**

1. Workflow Name: Run tests footlight-open-api-develop

Actions: Run unit tests.

1. Workflow Name: CI CD footlight-open-api-develop

Actions: Deployment to staging server if unit tests pass.

**Main Branch:**

1. Workflow Name: Run tests footlight-open-api-master

Actions: Run unit tests.

1. Workflow Name: CI CD footlight-open-api-master

Actions: Deployment to production server if unit tests pass.
#
# <a name="_muwuvnf3lbik"></a><a name="_qtn8chxi2jy8"></a>**ETL Pipelines**
## <a name="_buakaig3agrn"></a>**Overview:**

The process of Extracting, Transforming, and Loading (ETL) pipelines in the CMS development process is managed within two repositories: artsdata-planet-footlight and footlight-aggregator. These pipelines allow for the importation of data from the CMS (Content Management System) into Artsdata, as well as the importation of data from multiple sources into the CMS.
## <a name="_qmh1lsvxiq1y"></a>**Artsdata-Planet-Footlight**
### <a name="_37ignghm0xci"></a>**Steps involved:**

**Extraction:** 

- Data is fetched from the CMS using the footlight-open-api.
- The fetched data is in JSON format.

**Transformation:**

- The fetched data in JSON format undergoes transformation using Ontotext Refine.
- Transformation involves converting JSON data into Turtle files (ttl).

**Loading:**

- Transformed data in Turtle format is uploaded to the artsdata database using the HTTP POST API provided at <http://api.artsdata.ca/databus/>.
### <a name="_z2iftpccqgoq"></a>**Workflows:**

**Export Tout Culture Calendar to Artsdata:** This workflow exports for exporting entities from the Tout Culture calendar to Artsdata.

**Export Signe Laval Calendar to Artsdata:** This workflow exports entities from the Signe Laval calendar to Artsdata.

**Export Culture Mauricie (DICI.ca) Calendar to Artsdata:** This workflow exports entities from the DICI.ca calendar to Artsdata.

**Export ArtscCultureNB Calendar to Artsdata:** This workflow exports entities from the ArtscCultureNB calendar to Artsdata.

**Export Indigenous Performances Calendar to Artsdata:** This workflow exports entities from the Indigenous Performances calendar to Artsdata.

**Export NAC Osaka Calendar to Artsdata:** This workflow exports entities from the NAC Osaka calendar to Artsdata.

**Export Tourisme Mauricie Calendar to Artsdata:** This workflow exports entities from the Tourisme Mauricie calendar to Artsdata.

### Schedule ###  
These workflows are scheduled daily.


## <a name="_lwrktucqex2k"></a>**Aggregator**
### <a name="_q53qyvt5kcex"></a>**Steps involved:**

**Extraction:** 

- Data is fetched from Artsdata from the source http://kg.artsdata.ca
- The fetched data is in RDF format.

**Transformation:**

- The fetched data in RDF format undergoes transformation.
- Transformation involves converting RDF data into JSON.

**Loading:**

- Transformed data in JSON format is uploaded to the Footlight-CMS.
### <a name="_uyvsloei1fnt"></a>**Workflows:**

**Ville de Laval Aggregator:** 

- Workflow to import entities from the Ville De Laval source in Artsdata to Signe-Laval calendar in Footlight CMS.
- Runs at 1:00 AM ET every Thursday.

**Co-motion Aggregator:** 

- Workflow to import entities from the Co Motion source in Artsdata to Signe-Laval calendar in Footlight CMS. 
- Runs at 1:00 AM ET every Thursday

**Salle Odyssee Aggregator:** 

- Workflow to import entities from the Salle Odyssee source in Artsdata to the Tout-Culture calendar in Footlight CMS. 
- Runs at 2:00 AM ET every Thursday

**Ville de Gatineau Aggregator:** 

- Workflow to import entities from the Ville de Gatineau source in Artsdata to the Tout-Culture calendar in Footlight CMS.
- Run at 3:00 AM ET every Thursday

**Tourisme Mauricie Aggregator:**

- Workflow to import entities from the Tourisme Mauricie source to Culture Mauricie calendar in Footlight CMS. 
- Converts JSON data to RDF using OntoRefine and uploads it to CMS

**Shawinigan Aggregator:**

- Workflow to import entities from the Shawinigan source to Culture Mauricie calendar in Footlight CMS. 
- Converts JSON data to RDF using OntoRefine and uploads it to CMS.
- Run at 5:00 AM ET every day.

**Cogeco Aggregator:**

- Workflow to import entities from the Cogeco source to Culture Mauricie calendar in Footlight CMS. 
- Converts JSON data to RDF using OntoRefine and uploads it to CMS.
- Run at 4:00 AM ET every day.

**Culture 3r Aggregator:**

- Workflow to import entities from the Culture 3r source in Artsdata to Culture Mauricie calendar in Footlight CMS. 
- Runs at 3:00 AM ET every day.

**Complexe Culturel Aggregator:**

- Workflow to import entities from the Complexe Culturel source in Artsdata to Culture Mauricie calendar in Footlight CMS. 
- Runs at 3:00 AM ET every day.