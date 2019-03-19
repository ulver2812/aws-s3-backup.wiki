![settings](https://raw.githubusercontent.com/ulver2812/aws-s3-backup/milestone-1.6.0/aws-s3-backup-icon.png)

# Introduction

This app allows you to use AWS (Amazon Web Services) S3 as backup system for desktop environments. 
Like Dropbox or Google Drive app you can backup your important data on AWS S3. 
This desktop app allows you to configure 3 different types of backup job (One time, recurring, live) to backup your data in an S3 bucket.

- **One time:** the backup job will be executed only one time as programmed.
- **Recurring:** the backup job will be executed periodically as programmed.
- **Live:** any time a file associated with the backup job changes it will be transferred to the S3 bucket.

This is a cross platform app, built with Electron, so you can use it on Windows, Mac and Linux.