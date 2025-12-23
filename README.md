#  **👦🏽Face Detection System using AWS Rekognition**

### A serverless face detection project built on AWS that automatically analyzes uploaded images to detect human faces and extract attributes like age range, gender, and emotions.
---
## 📌 Project Overview

When a user uploads an image to an Amazon S3 bucket:

1. An S3 event triggers an AWS Lambda function


2. Lambda calls AWS Rekognition DetectFaces API


3. Rekognition analyzes the image


4. Results are returned and logged in CloudWatch
---

## 🏗️ Architecture

### **Services Used:**

Amazon S3 – Image storage

AWS Lambda – Backend processing

AWS Rekognition – Face detection & analysis

IAM – Access control

Amazon CloudWatch – Logs & monitoring


### Flow:

User → S3 → Lambda → Rekognition → Lambda → CloudWatch

![Reference Image](/img/drow.png)
---

## ⚙️ Prerequisites

AWS Account

Basic AWS Console knowledge

Images containing human faces (JPG / PNG)
---

## 🚀 Step-by-Step Implementation

### **Step 1: Create S3 Bucket**

1. Open AWS Console → S3


2. Click Create bucket


3. Bucket name: face-detection-input-bucket


4. Region: Choose any (keep same for all services)


5. Keep Block Public Access = ON


6. Create function

![Reference Image](/img/s3.png)


## Step 2: Create IAM Role for Lambda 📝

1. Go to IAM → Roles → Create role


2. Select AWS Service → Lambda


3. Attach policies:
``` 
AmazonRekognitionFullAccess

AmazonS3ReadOnlyAccess

CloudWatchLogsFullAccess
```

4. Role name: lambda-face-detection-role


5. Create role

![Reference Image](/img/iam-role.png)
---

## Step 3: Create Lambda Function **λ** 

1. Open AWS Lambda → Create function


2. Function name: face-detection-lambda


3. Runtime: Python 3.10


4. Execution role: Use existing role


5. Select lambda-face-detection-role


6. Create function

![Reference Image](/img/lambda.png)
---
![Reference Image](/img/lambda-2.png)
---

## Step 4: Add Python Code to Lambda 🧑‍💻

Replace the default Lambda code with the following:
``` python
import boto3
import json

def lambda_handler(event, context):
    rekognition = boto3.client('rekognition')

    bucket = event['Records'][0]['s3']['bucket']['name']
    image = event['Records'][0]['s3']['object']['key']

    response = rekognition.detect_faces(
        Image={
            'S3Object': {
                'Bucket': bucket,
                'Name': image
            }
        },
        Attributes=['ALL']
    )

    return {
        'statusCode': 200,
        'faces_detected': len(response['FaceDetails']),
        'face_details': response['FaceDetails']
    }
 ```

Click Deploy.

---

Now Lambda will trigger automatically when an image is uploaded.


---

## Step 5: Test the Project 🧪

1. Upload a human face image to the S3 bucket
* # First image uploading in the bucket :-
   ![Reference Image](/img/uploads3-1.png)

   ![Reference Image](/img/person.jpg)

    # Second image uploading in the bucket :-
   ![Reference Image](/img/uploasS3-2.png)

   ![Reference Image](/img/person1.jpg)




2. Go to Lambda → Monitor → CloudWatch Logs

3. Open the latest log stream


4. Verify detected faces and attributes 
 
---

## 📊 Output:

* ### First image output :-
 ![alt text](/img/lambda-output.png)

* ### Second image output :-
 ![alt text](/img/lambda-output-2.png)
---
## ✅ Conclusion

This project demonstrates practical use of AWS AI services with a fully serverless architecture and is ideal for learning, demos, and interviews.
---

