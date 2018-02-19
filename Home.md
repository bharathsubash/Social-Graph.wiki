### **Steps:** 
* Parse and load valid email address
* Get unique emails based on message id
* Aggregate email count from every contact to every other contact(based on "TO","CC" & "BCC"). 
* Apply page rank algorithm on aggregated values. 
* Use Neo4j to maintain/retrieve relationship graphs.

### **Preprocess :**
Ignore emails from outside the organization.