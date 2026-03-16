# AWS Lambda and API Gateway Lab Assignment
 
## Student Information
 
| Field | Details |
|-------|---------|
| **Name** | Bhavik Kantilal Bhagat |
| **A Number** | A00494758 |
| **Course** | MCDA 5550 - Mobile Development - AWS Module |
| **Assignment** | Part5 - Question and Answer |

---

---

## Table of Contents
- [Project Structure](#project-structure)
- [Part 1: Create a Lambda Function](#part-1-create-a-lambda-function)
- [Part 2: Create and Configure API Gateway](#part-2-create-and-configure-api-gateway)
- [Part 3: Test the API Endpoint](#part-3-test-the-api-endpoint)
- [Part 4: CloudWatch Monitoring and Logging](#part-4-cloudwatch-monitoring-and-logging)
- [Summary Checklist](#summary-checklist)
- [Key Takeaways](#key-takeaways)

## Project Structure

### Part 1: Create a Lambda Function (Python/Node.js)
#### Overview
Create a Lambda function using Python or Node.js to handle API requests.

#### Step-by-step Instructions
1. Navigate to the AWS Lambda console.
2. Click on **Create Function**.
3. Choose **Author from scratch**.
4. Provide a function name (e.g., `StudentAPIFunction`).
5. Select the runtime (Python 3.12).
6. Write or upload the code in the code editor.
7. Save and deploy the function.

![Lambda Function Name](screenshots/1_1_lambda_fn_name.png)
![Lambda Code Editor](screenshots/1_2_lambda_code_editor.png)

#### Expected Results
- Lambda function is created and deployed successfully.

#### Troubleshooting Tips
- Ensure the IAM role has the necessary permissions.
- Check for syntax errors in the code.

### Part 2: Create and Configure API Gateway (REST API with GET method)
#### Overview
Set up an API Gateway to expose the Lambda function as a REST API.

#### Step-by-step Instructions
1. Navigate to the API Gateway console.
2. Click on **Create API** and select **REST API**.
3. Configure the API settings.
4. Create a resource `/studentapi`.
5. Add a **GET** method to the resource.
6. Integrate the GET method with the Lambda function.
7. Enable CORS for the API.
8. Deploy the API to the **dev** stage.

![REST API Creation](screenshots/2_1_API_Gateway_REST.png)
![API Configuration Settings](screenshots/2_2_API_Gateway_REST_Config.png)
![Student API Resource](screenshots/2_3_AG_studentapi.png)
![GET Method Configuration Step 1](screenshots/2_4_AG_GET_method_1.png)
![GET Method Configuration Step 2](screenshots/2_5_AG_GET_method_2.png)
![Enable CORS](screenshots/2_6_AG_Enable_CORS.png)
![Deploy API](screenshots/2_7_AG_Deploy_API.png)

#### Expected Results
- API Gateway is configured and deployed successfully.

#### Troubleshooting Tips
- Verify the Lambda function permissions.
- Ensure the API Gateway resource path is correct.

### Part 3: Test the API Endpoint
#### Overview
Test the API endpoint to ensure it works as expected.

#### Step-by-step Instructions
1. Copy the **Invoke URL** from the API Gateway console.
2. Open a browser and paste the URL to test.
3. Use the API Gateway test console for additional testing.

![Invoke URL Test](screenshots/3_1_Test_API_URI.png)
![API Gateway Test Console](screenshots/3_2_Test_API_Console.png)

#### Expected Results
- The API returns the expected response.

#### Troubleshooting Tips
- Check the API Gateway logs for errors.
- Ensure the Lambda function is correctly integrated.

### Part 4: CloudWatch Monitoring and Logging
#### Overview
Monitor and debug the Lambda function using CloudWatch logs.

#### Step-by-step Instructions
1. Navigate to the CloudWatch console.
2. Open the **Log Groups** page.
3. Select the log group for the Lambda function.
4. View the log streams and events.

![CloudWatch Log Groups](screenshots/4_1_CloudWatch_LogMgmt.png)
![Lambda Log Streams](screenshots/4_2_CloudWatch_LogStreams.png)
![All Log Events](screenshots/4_3_CloudWatch_LogEvents_All.png)
![Latest Log Events](screenshots/4_4_CloudWatch_LogEvents_Latest.png)

#### Expected Results
- Logs show the execution details of the Lambda function.

#### Troubleshooting Tips
- Ensure logging is enabled in the Lambda function.
- Check for errors in the log events.

## Summary Checklist
- [x] Lambda function created and deployed.
- [x] API Gateway configured and deployed.
- [x] API endpoint tested successfully.
- [x] CloudWatch logs verified.

---

Reference AI Chatlink: https://claude.ai/share/3ccc4024-449f-4d17-99ce-b95871979ec9