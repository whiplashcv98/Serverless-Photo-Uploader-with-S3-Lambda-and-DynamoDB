# Serverless-Photo-Uploader-with-S3-Lambda-and-DynamoDB
This project outlines the steps to build a simple serverless photo uploader on AWS. The application is designed to automatically process image uploads and store their metadata without requiring any server management.
OVERVIEW
The goal is to create a fully automated, serverless system that:

Allows users to upload images (JPG or PNG) to an S3 bucket.

Triggers a Lambda function automatically when a new image is uploaded.

The Lambda function extracts and stores metadata (e.g., image name, size, and upload time) into a DynamoDB table.

Services Involved
Amazon S3: Used as the primary storage for the uploaded image files.

AWS Lambda: A compute service that runs code in response to events, such as a file upload to S3.

Amazon DynamoDB: A fast and flexible NoSQL database service used to store the image metadata.

The application follows an event-driven architecture.

Step-by-Step Instructions
Step 1: Set up your S3 Bucket
Create a new S3 bucket (e.g., photo-uploader-demo).

Configure Event Notifications to trigger a Lambda function whenever a new object is created (PUT event) in the bucket.

Step 2: Create a DynamoDB Table
Create a new DynamoDB table.

Name the table (e.g., PhotoMetadata).

Define the Partition Key as photo_name with a String type.

Step 3: Create the Lambda Function
In the Lambda console, create a new function.

Choose a runtime (Python or Node.js are good choices).

The function's code should be designed to:

Be triggered by the S3 PUT event.

Extract metadata from the event object, such as the file name, file size, and upload time.

Use the extracted metadata to create a new item in the DynamoDB table.

Step 4: Grant Permissions
Create or attach an IAM Role to your Lambda function.

The role must have the following permissions:

s3:GetObject on the S3 bucket to read file metadata.

dynamodb:PutItem on the DynamoDB table to write the metadata.

Step 5: Connect S3 to Lambda
In the S3 bucket's Properties section, go to Event Notifications.

Add a new notification and configure it to:

Send events for PUT operations.

Set the Suffix to .jpg or .png to only trigger for image uploads.

Select the Lambda function you created as the destination.
