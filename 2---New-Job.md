# New Job

Go to "Menu => New Job".

## New Job Section
- **Name**: the job's name.
- **Description**: the job's description.
- **S3 Bucket Name**: the S3 bucket name that you want to use for this job.
- **Sync deleted files**: Flag this if you want that the files that exist in the S3 bucket but not in the local drive are deleted during sync.

## Schedule Section
- **One Time**: the backup job will be executed only one time as programmed.
- **Recurring**: the backup job will be executed periodically as programmed.
- **Live**: any time a file associated with the backup job changes it will be transferred to the S3 bucket.
- **Start Date**: The job's start date (only for 'One Time' and 'Recurring' jobs).
- **End Date**: The job's end date (only for 'Recurring' jobs).
- **Months, Days of Month, Day, Time**: the job's interval, next time schedule starting point. (only for 'Recurring' jobs).
- **Max job duration**: The job's max duration in minutes (only for 'One Time' and 'Recurring' jobs).

## Selected files and directories Section
Through this section you can select the files and folders associated to the job that will be sync with the S3 bucket.

![settings](https://raw.githubusercontent.com/ulver2812/aws-s3-backup/milestone-1.6.0/preview/2.PNG)