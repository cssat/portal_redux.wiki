The source of our data comes from DCYF. They transfer tables to us every quarter via their MFT site. Every quarter, we must pull the data, upload it to our AWS account ([log in with UW NetID](https://idp.u.washington.edu/idp/profile/SAML2/Unsolicited/SSO?providerId=urn:amazon:webservices)). This database is hosted on AWS RDS under **legacy-ca-ods**. RDS instances contains a D: drive to store files, and files can be uploaded to the D: drive by first uploading unzipped files to the AWS S3 bucket that has file access to CA_ODS: **dcyf-fldw-in**. There are also zipped datasets from past quarters stored in the S3 bucket **dcyf-data-extracts**. When uploading data, be sure to upload zipped files to dcyf-data-extracts, and unzipped files to dcyf-fldw-in, both in folders indicating the corresponding quarter. Once the files are uploaded to S3, scripts loading that data into RDS and into the proper tables can be executed.


Here is the run order for files in `upload-data`:

1. `load_from_s3` - load data from S3 to D: drive (be sure to find all replace all to make sure the data is being pulled from the correct S3 folder)
1. `drop_constraints` - drops constraints and rows added during previous processing
1. `load_base_data` - bulk loads data from D: drive into base tables
1. `add-constraints` - adds constraints and rows to be filled during processing
1. `update_last_dw_transfer` use script to update the cutoff_date to the date of the last datawarehouse transfer (cutoff_date is used in most subsequent procedures, so this step is very important)

To further monitor the files in D: drive and tasks, [this Amazon doc](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/User.SQLServer.Options.S3-integration.html) should help.
