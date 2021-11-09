**Question**: What kind of GUI do we need? What features do we need on the GUI?

**Answer**: You need to provide a GUI to facilitate the interaction between the user of the system and the database.

***

**Question**: When deleting records (Public Health Worker, Person, Facility, etc) through the application interface should say delete be a soft (keep a record in DB table with a flag to not display in the interface) or hard (delete record from database) delete?

**Answer**: It should be soft delete. In case this person had already performed some activity, then we will be able to track it otherwise it would not be possible to reply to many queries properly.
But, this person will not appear in any listing in any of the future queries.

***

**Question**: In the main project description, in the What should you submit section, it is mentioned that we need to submit the implementation code. What do you mean by that? SQL scripts? The code for the GUI?

**Answer**: Both

***

**Question**: It is also mentioned that we should show constraints in the ER diagram such as the FDs. However, we have never seen an example of an ER diagram with the FDs included on the diagram. Can we just write them in the report instead of the diagram?

**Answer**: Yes, providing them in the report is fine.

***

**Question**: In the grading scheme document, under what our report should contain, the 5th point mentions that the report must include the functionalities implemented to satisfy requirements. What is meant by that? Can you give an example?

**Answer**: You can provide snapshots of screens for the major functionalities requested.

***

**Question**: We also wanted to clarify if we needed to update our ER diagram after the analysis and decomposition (id needed). We were going to include the updated relation schemes in the report but should we also include the updated ER diagram?

**Answer**: Yes, it will be easier for yourself and other developers in the future to build on top of your project with an updated ER diagram that reflects the latest state of your database.