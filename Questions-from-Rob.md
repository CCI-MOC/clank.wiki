* How many users are using GIJI?

We have not really announced GIJI to all our users. Most users so far are our internal interns/engineers and a few professors.

* Improving the documentation to talk about the overall design

Rob has a very good graph which illustrates the overall design really well. We have it showing at the OpenStack Boston summit.

* Are there any plans to move to a micro-architecture approach to GIJI?

GIJI has already implemented based on the micro-architecture. It would be great if we could be specific on what kind of micro-architecture approach we want to have to GIJI

* What specifics can Lucas provide as to how GIJI will support CICI and or Data Verse? Any change to Database?

For code examples, please go to the cici server. No changes to the database.

For the general idea, from Cloud Dataverse, we can use the `compute batch` button to send over multiple datasets from CDV to GIJI (we put the container names as URL parmeters and use the dataverse api to get the data files names). And from GIJI, we regroup the information and combine the python script along with the container names into a JSON object. After that, we use `requests` to send the JSON to the `conclave-web`.