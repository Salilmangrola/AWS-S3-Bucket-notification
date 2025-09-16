# AWS-S3-Bucket-notification
This is a demo of an AWS task where we will get email notification whenever any modification is made to our s3 bucket objects.
Follow the below steps to implement:

Step 1: Create a S3 bucket
Step 2: Create a SNS topic, in the created SNS topic add a subscription(email) and confirm it(you will receive an email on the mentioned email id).
Step 3: Create an IAM policy(template is attached in repository).
Step 4: Create an IAM role and attach above policy to it.
Step 5: Create a lambda function(template is attached in repository).
Step 6: Add lambda trigger(Use created S3 bucket), select the event type for all the objects.
Step 7: Add destination, use created SNS topic. 
Step 8: Test it by adding, deleting objects.
