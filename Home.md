# Introduction and background

From SQL Server 2012, Microsoft has introduced a new deployment model in SSIS called the project deployment model. This new model has great benefits in terms of managing SSIS project deployments, executions, and configurations. With every new version of SQL Server, SSIS Catalog is also getting upgraded with new features. In this article, I will describe how we can migrate our existing SSIS Integration Services Catalog from one SQL server to another.  

SSIS Integration services catalog consists of the following artifacts:
SSIS Builds (.ispac files): Contains several SSIS packages with project and package parameters.
Environments (Typically used to store configurations of your SSIS projects). These variables are used to configure the SSIS project and package parameters of SSIS projects.

**The need for this activity might arise when:**
* you are migrating your SQL server to a new server. 
* upgrading the SQL server to a new server on a separate machine.
* setting up a new SSIS environment from the existing setup, etc.

This small utility will help you migrate your existing SSIS catalog in a few clicks. 

# How to download



# About the wizard

This quick wizard once installed, can be launched from SQL Server Management Studio (SSMS) 2018 or SQL Server Data Tools (SSDT) 2017 for Visual Studio 2017. Alternatively, you can use it as a standalone tool if you don't wish you add it as a plugin. 

## Sources & Targets

It supports the following source and target types. 
SSIS for SQL Server - SSIS catalog enabled in SQL Server. 

SSIS for Azure Data Factory - This is used when you want to run SSIS packages in Azure using Azure data factory pipelines. 

File System - SSIS Catalog exported to the file system. If you don't have direct connections between source and target SSIS catalog and want to migrate the SSIS catalog. We can follow the below steps to do this.
Choose the source as SSIS in SQL Server or SSIS in Azure Data Factory.
Choose the target as a File system and choose a suitable windows folder location.
Download the catalog as per choices. 
Copy the downloaded Catalog folder to the target server.
Use again the same utility on the target server and this time choose the source as a file system with the folder you copied in the above step.
Choose target server SSIS in SQL server or SSIS in Azure Data Factory as applicable.
and finish the migration with further choices.

This utility supports all types of migrations using the above types of sources and targets except the File system to file system. 

We'll see a quick demo on how to migrate SSIS Catalog from on-premise SQL Server to SSIS in Azure Data Factory.

### Choose Source 

### Choose Target
Choose from the Target Type drop-down SSIS in Azure Data Factory. 
Provide Azure SQL Server hostname, admin SQL server authentication user name, and password.
Note: This utility only supports SQL authentication for Azure SSIS at the moment. 




