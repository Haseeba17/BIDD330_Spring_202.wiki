# **Medallion architecture**

Medallion Architecture is a data architecture pattern used in modern data platforms (especially with tools like Databricks, Delta Lake, Snowflake, etc.) to organize data into progressive layers of quality and refinement. It serves as a data design blueprint tailored for organizing data within a lake house environment. Its primary aim is to enhance the structure and quality of data gradually as it traverses through successive layers of the architecture, progressing from Bronze to Silver to Gold layers.

****Bronze layer****


The Bronze layer serves as the initial landing ground for all data originating from external source systems. Datasets within this layer mirror the structures of the source system tables in their original state, supplemented by extra metadata columns such as load date/time and process ID. The primary emphasis here is on Change Data Capture, enabling historical archiving of the source data, maintaining data lineage, facilitating audit trails, and allowing for reprocessing if necessary without requiring a fresh read from the source system.

**Silver layer**


The next layer of the lakehouse is the Silver layer. Within this layer, data from the Bronze layer undergoes a series of operations to a “just-enough” state (which will be discussed in detail later). This prepares the data in the Silver layer to offer an encompassing “enterprise view” comprising essential business entities, concepts, and transactions.

****Gold layer****


The last layer of the lakehouse is the Gold layer. Data within the Gold layer is typically structured into subject area specific databases, primed for consumption. This layer is dedicated to reporting and employs denormalized, read-optimized data models with minimal joins. It serves as the ultimate stage for applying data transformations and quality rules. Commonly, you will observe the integration of Kimball-style star schema based data marts within the Gold Layer of the lakehouse.

<img width="1747" height="840" alt="Screenshot 2026-04-26 152034" src="https://github.com/user-attachments/assets/62b0ffc6-324d-4198-ba71-f3108ef6142e" />


****Different Data Layers in a Medallion Architecture****


Now that you know what a medallion architecture consists of, let’s see how it can help in data lake organization. There is not much debate on the bronze layer and the gold layer. The former is just the raw data plus metadata. The latter is the equivalent of the data mart layer in the traditional data warehouse ecosystem, which contains the consolidated and aggregated data ready for reporting usage. It is the silver layer that warrants some deeper dive.

By definition, the silver layer contains transformed data. It prepares data from diverse sources into a unified view, and gets it ready for transforming further into the Gold Layer. The data engineering paradigm associated with the silver layer is usually ELT, which typically applies only minimal or “just-enough” transformations during the loading process of the Silver layer. These “just-enough” transformations typically include the following tasks:

- Data cleansing: Also known as data cleaning or data scrubbing, data cleansing is the process of identifying and correcting errors, inconsistencies, and inaccuracies in a dataset to improve its quality and reliability for analysis and decision-making. It is a crucial step in the data preparation process and is typically performed before data analysis or integration. Some common tasks involved are: removing duplicates, correcting typos, standardizing data formats (especially date and address), handling missing values, etc.

- Data verification: Data verification is the process of ensuring that data is accurate, consistent, and reliable through various validation techniques. It usually includes validating data based on known quality control measures, confirming data meeting corporate data governance policies, resolving Inconsistencies by cross-referencing different data sources or applying business rules and logics, standardizing and normalizing data, and handling outliers.

- Data conforming: Data conforming refers to the process of ensuring that data adheres to specific standards, formats, or requirements. It involves transforming and standardizing data to make it consistent and compatible with a particular data model, schema, or system. Data conforming is essential for integrating data from diverse sources, ensuring interoperability, and facilitating data analysis, reporting, and exchange.

- Data matching for integration purpose: To provide a unified and consistent view of an enterprise, data from different sources must eventually be consolidated and integrated. In order to make data consolidable, you must bring together data from disparate sources, identify and determine the relationships between records across different datasets or sources, and transform them into consistent and coherent formats. The latter is usually achieved by generating a universal primary key for different datasets of the same data entity.

After these tasks, the data in the silver layer is meaningful and consolidable, ready to be served to the gold layer. The next question then: should you perform more transformations in the silver layer? As mentioned previously, between this cleansed state and the gold layer, there are many other transformations that can happen, typical of which are column calculations, join/merge, and aggregations. This is a highly debatable question and a lot of times the answer depends more on personal preferences, not science. The general rule of thumb is that, without clear indication that a transformation is needed in multiple places and implementing it can save a significant amount of time and resources, don’t add extra work. There are always many transformations that you can perform based on project-specific needs and business rules. But most of these should be reserved for data loading tasks from the silver layer to the gold layer.

The silver layer is often being compared to the ODS and DWH layers in the traditional data warehouse architecture. It is worth noting that these three serve very similar purposes, which is largely collecting and preserving the entirety of enterprise data. Thus they do share some common characteristics. However, there are distinctive differences among them since they are designed following different methodologies. A data warehouse is usually organized by subject areas, which implies a defined relationship among tables and hierarchies. In a silver layer, data should remain in the original data schema, only with the addition of minimum transformation required. An ODS is usually a collection of data from different transaction systems, with some ETL effort to provide integration to the data, such as a common key. This bears some resemblance to the silver layer. However, as discussed above, the silver layer should only have just-enough transformations, where in most ODS, there are a certain degree of further calculations, joins, and aggregation to satisfy the needs of operational reporting.

****The General Design Pattern of Medallion Architecture****


Medallion Architecture is a data design pattern for better data organization. It is not a data model. It is neither dimensional, nor data vault, nor relational. Instead, a system built under the medallion architecture can hold files/tables designed on any of these modeling principles. Similarly, medallion architecture can fit into many data management ecosystems, such as data warehouses, data lakes, and/or lake houses. As discussed at the very beginning of this blog, data lakes consist of data files of raw format and are cheaper, more flexible, and more scalable, and data marts usually adopt Kimball style star schema and can provide better performance and better integrity for analytical purposes. As such, the bronze layer, which is the raw data plus metadata, usually resides in data lakes. The gold layer, which serves the reporting and analytical needs, usually resides in a dimensional data warehouse, but it can also be implemented in a data lake. The Silver Layer can be extremely flexible from a data modeling standpoint. It can adopt data models akin to 3rd-Normal Form structures, data vault models, or even no-SQL schema. You can even have all these in the same silver layer. This wide variety of data models means that the silver layer is usually built on a data lake, which provides enough flexibility for data models. So most likely, you will see a medallion architecture in a lake house environment, using a data lake for the bronze and silver layers, and a data warehouse for the gold layer.

It is even possible that the medallion architecture is being built on top of multiple data vendors. For example, you can have the bronze layer in three different clouds, holding data from different apps running on each cloud, build a silver layer in a specific cloud whose data transformation tools meet your needs best, and setup multiple gold layer datasets in different clouds for different reporting purposes, thus forming a multi-cloud data platform. All these setups can be fit into the medallion architecture perfectly.

<img width="1625" height="780" alt="Screenshot 2026-04-26 151857" src="https://github.com/user-attachments/assets/2b3d823e-96f3-42dd-9afa-87b6b6fbf20e" />
**Conclusion**

Medallion Architecture provides a clear and structured approach to managing data by organizing it into layers—Bronze, Silver, and Gold—each representing a higher level of data quality and usability. This layered design ensures that raw data is preserved while enabling progressive transformation into clean, reliable, and business-ready information. By separating data processing stages, it simplifies debugging, improves data governance, and supports multiple analytical needs, including reporting, dashboards, and machine learning.

Overall, Medallion Architecture is an effective and scalable solution for modern data environments, helping organizations turn complex, unstructured data into meaningful insights in a controlled and efficient way.