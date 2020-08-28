Welcome to the Synapse-HandsOn-QuickStart wiki!

Synapse Analytics
Capabilities for Exploratory environment
1.	Data 
a.	Configure linked services (Preview data , schema  - Json format , csv etc) 
b.	Realtime Streaming data – Synapse Link for Cosmos DB
c.	Custom Data Connectors /activity
2.	File formats supported – structured, unstructured
3.	Explore data in data source 
a.	Select top
b.	SQL on demand 
c.	Open rowset
d.	Bulk load
e.	Load data with spark notebook
4.	Coding experience 
a.	Import / Export / Clone
b.	Integration with Visual Studio, SSMS, Synapse workspace
c.	Debug 
d.	Process execution status 
e.	Schedule in the Runtime environment/ Trigger 
f.	Future roadmap – 
i.	CI/CD - DevOps / Git enabled in future (already available in Data Factory)
ii.	Python Kernel 
iii.	Auto ML: No-code experience
5.	Data Manipulation 
a.	SQL 
b.	Spark code
c.	ETL with Data Factory (No-code, Low-code)
d.	Virtual Datawarehouse
6.	SQL capabilities  
a.	Ansi SQL
b.	On- Demand SQL 
c.	CETAS
d.	Materialized views
e.	Result-set caching
7.	Spark capabilities
a.	Create a spark notebook for the SQL table read   
b.	Python libraries for modeling 
c.	Auto ML
d.	ONNX – to move the model across different platforms 
e.	Time travel for delta lake using spark
8.	Data Factory
a.	Reading a data source
b.	Orchestration- pipelines and execution
9.	Power BI 
a.	Connect to a PBI workspace and develop insights/visualizations
10.	Security
a.	Managed VNets
b.	IP firewall rules
c.	Endpoint
d.	Threat detection
e.	Row Level security 
f.	Column level security
g.	Dynamic data masking
h.	Transparent Data Encryption
i.	Synapse Roles – Workspace admin, sql admin, spark admin
*Active directory / single sign on 
*Underlying access permissions for the data lake 
11.	SQL Server management features – Transparent Data Encryption, Activity logs (identify the sql statements executed), Monitoring Query activity, Geobackup, Maintenance Schedule 
12.	Spark management features – Monitoring, Activity logs, metrics; Package config file 
13.	SQL Distribution 
a.	HASH distributed
b.	Round Robin
c.	Replicated
d.	Index 
i.	Clustered Columnstore Index 
ii.	Clustered Index 
iii.	Heap 
iv.	Nonclustered indexes
v.	Ordered Clustered Columnstore Index
14.	Pricing 
a.	Synapse workspace creation: It should not cost anything. 
b.	Spark Pool Pricing
i.	No Auto Scale /Auto Scale
ii.	AutoPause
c.	SQL Pool Pricing:
i.	Pool compute 
1.	DWU = DTU  * 7.5 
2.	cDWU = DTU * 9
d.	On demand SQL pricing : Query Scenario calculation 
i.	30 execution times /month; 0.5 TB per execution times
Calculation : 30 * 0.5 * 6.75 = $101.25 (Monthly cost))
(On Demand SQL + Create External table is a cost efficient way to read big data and Extract/Summary needed data to SQL tables.)



