### _Welcome to the Database Management wiki, this document aims to provide information on the database that is developed and it's structure and information surrounding it._ 

### Define data types:
Identify the types of data that your web app will handle, such as images, videos, audio, and other unstructured data. Determine how you will store this data in your NoSQL database and what kind of data structure is appropriate.

•Images

•Videos

•Audio files

•Structured – relational data - User information, ML model information and storage

### Database type: 
NoSQL databases come in several types, such as document-oriented, key-value, column-family, and graph databases. Choose the type of database that is best suited for your data and application requirements.
•	Mongo DB - is Document oriented but can also store images,audio and videos

o	Dynamic DB – non relational

o	Mongo DB uses collections – equivalent to a table in a relational DB. A collection is made of documents, which is equivalent to a record in a relational DB table. 

o	Each document will store a user and consist of other information which will make them unique such as an ID, first and last names and email. 

      	      Will also contain data associated with each user – 

      	      Each data will have a piece of ID associated and have the User ID

o	Data is stored in JSON format so it is easier to work with using python framework

Define data model: 
Data will be referential (multiple collections linking each other)
•	ML Model

o	Model ID

o	Model Type

o	Captcha Type/s

o	History collection?


•	Users 

o	ID

o	First Name

o	Last Name

o	Email

o	Username

o	Password?

o	Date

o	Multimedia_Data_ID 


•	Multemedia_Data

o	ID

o	Data type

Determine access patterns: 
•	Web based client – 
•	What are the queries of the DB?
o	User wants to see the progress of their captcha breaking on their account.
o	User wants to upload a set of captchas in their own account.
o	User wants to see statistics of individual captcha breaking. 
o	User wants to see statistics of a class of captchas being broken.






