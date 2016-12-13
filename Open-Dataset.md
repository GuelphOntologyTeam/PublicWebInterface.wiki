# Open Dataset
Main purpose of Open Dataset is to allow admin to publish dataset of specific topic to allow public to download related data files. And we allow public to use it for general interested, or research. It is intended to provide information to help improve health and wellness of cat which aligns with our company mission. All the sensitive information is muted in those datasets. We follow the strict privacy and data collection policy.

The difference of Open Dataset with Population Stats is that it is less interactive and just list of complicated data files on the server which allow user to download. It is inspired by Open Data - Open Government from Canadian Government website http://open.canada.ca/en/open-data

# Development Progress
* Front End has finished functionalities for publishing, listing, viewing detail, and searching
* Missing Editing Published Dataset UI
* Missing back end endpoint api due to the time constraints
* Front End team has wrote some **minimum** php server side codes to testing the UI and make it functioning. The follow section will give an instruction about how to set it for testing or use the feature. However, it still needs backend team to write well tested api endpoint. 

# Make Open Dataset Live or Run it for Testing UI
1. Setup apache server (for mac development use MAMP)
2. Create mysql database in apache sever with the sql script in https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublishDataset/open_data_sql.sql
   You can use phpMyAdmin import function to upload sql script and create database
3. Place publishdataset.php, retrievedataset.php, retrievedatasetlist.php to Apache server and update host url in those file
4. Update Ajax call base url in OpenDataset.jsx (line #29, #66, #100, #134, #172, #208) and PublishDataset.jsx (line #97)
5. Try to publish new dataset and upload new data resource. The newly published dataset will have working download link to data files. Old data in database will have broken download link since the upload files are not transferred to your server. 
   
Link to OpenDataset.jsx https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/OpenDataset/OpenDataset.jsx
   
Link to PublishDataset.jsx https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublishDataset/PublishDataset.jsx

# Json Format
    dataPost: {
        title:e.target.title.value,
        publisher:e.target.publisher.value,
        subject:e.target.subject.value,
        description:e.target.description.value,
        license:e.target.license.value,
        keywords:e.target.keywords.value,
        resourceList:this.state.resourceList
      }

For more data format, see examples in 
PublishDataset.jsx
https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/PublishDataset/PublishDataset.jsx
OpenDataset.jsx 
https://github.com/GuelphOntologyTeam/PublicWebInterface/blob/master/src/components/pages/dashboard/OpenDataset/OpenDataset.jsx
