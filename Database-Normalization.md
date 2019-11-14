## As the data requirement increases, database complexity increases, and the need for normalization increases.

***

Database normalization follows the principle of '_divide and rule_' by organizing data into logical, independent, but related data. Specifically, normalization is a technique of organizing data into multiple related tables, to minimize data redundancy. ([SOURCE](https://www.youtube.com/watch?v=xoTyrdT9SZI)) 

This decreases problematic data organization in our databases that minimally can cause inefficiencies as the data grows, but can also lead to inaccurate data as one or more aspect of the information changes and is not updated correctly. These _inefficiencies_ fall into three categories: insertion, deletion, and updation. 

**Types of Normalization:**
1st normal form is the basic requirement for your database to meet minimal industry standards.
* Each column should contain only single values.
* Each column should contain values that are the same type of data.
* Each column should have a unique name.
* The order in which you store the data in the table does not matter.

2nd normal form requires that the table is already in 1st normal form, and that it does not have any partial dependancies - when an attribute cannot be referenced just with the primary key, but cannot be referenced without the primary key either. 
* Often it is necessary to divide your data into multiple, related tables.
* Remember that a primary key can be a composite of two attributes. 

3rd normal form requires that the table is already in 2nd normal form, and that it does not have any transitive dependancies- when an attribute on the table depends entirely on an attribute other than the primary key. 
* Arrange your data in multiple, inter-related tables without partial or transitive dependencies.  




