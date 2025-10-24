This project involves building and deploying multi-agent systems using AWS Strands  on Amazon Bedrock . Worked on this on my interest in building Generative AI (GenAI) applications or understanding how to use foundation models and Bedrock.

I have attended the workshop help in AWS along with Meta. This workshop ran as part of an AWS event ran using the us-east-1, N. Virginia Region (preferred) instance using sagemaker. 

The workshop contains a number of examples of how to work with Meta Llama models, Strands, and AgentCore.

Strands is the model-agnostic and open source SDK that takes a model-driven approach to building and running AI agents with just a few lines of code. Strands integrates seamlesly with Amazon Bedrock's foundation models,
giving users the freedom to choose the most suitable foundation model for their use cases.
Llama 4 Scout and Llama 4 Maverick  are the first open-weight and natively multimodal models with long context length support and a mixture-of-experts (MoE) architecture. 
When combined with autonomous AI agents  that can intelligently identify the next appropriate actions to take, users can unlock scalable, secure, and flexible multimodal AI innovation. 
Llama 4 models on Amazon Bedrock power these AI systems to deliver robust automation across diverse, complex workflows with enhanced contextual understanding and scalability.

The Workshop contained the following:

Designing multiple autonomous agents powered by the Llama 4 Scout and Maverick models
Using native Amazon Bedrock features and easily integrating with AWS Strands
Deploying a fully operational Expense Processing Agent with the Amazon Bedrock AgentCore Runtime, showcasing how AI-driven automation can seamlessly fit into enterprise workflows.
By completing this I gained expertise to architect, build, and launch advanced agent-based applications on Amazon Bedrock using Llama 4 models and AWS Strands.

Workshop Structure
The workshop is organized into three sections to provide hands-on experience with building agents:

Prerequisites
Running your agent locally
Deploying on AgentCore
Learning Objectives
Configure and use Amazon Bedrock with Llama 4 Scout and Maverick models for AI-powered document processing
Design and implement multi-agent architectures using AWS Strands framework
Deploy agents using the Amazon Bedrock AgentCore Runtime for production environments
Create specialized agents with distinct roles (OCR, classification, processing, orchestration)
Transform unstructured AI outputs into structured business data
Create scalable solutions for document-heavy business processes

The workshop used following models which integrated meta models on AWS Bedrock using AWS strands as the SDK, which is added here - https://github.com/aws-samples/Meta-Llama-on-AWS.

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Agentic AI systems shift from passive content generation to autonomous and goal-driven behavior that can reason through multi-step goals.
When developing agentic systems, it can be helpful to build, test, and run locally at first. 
AWS Strands Agents  helps by providing a simple, model-driven framework that requires minimal setup. Strands abstracts complex agent orchestration and makes it easy to standardize the use of tools , the primary mechansism for extending agent capabilities. 
Strands also abstracts the complex orchestration of agent lifecycles, conversation management, and error handling, allowing developers to focus on business logic rather than infrastructure concerns.

When we created our custom kernel in the Prerequisites section, we installed the following packages:

pydantic: A library for data validation
boto3: The AWS SDK for Python
pillow: A Python library for image processing
pandas: A powerful data manipulation and analysis library
strands-agents: The AWS Strands Agents SDK
strands-agents-tools: The extension library of pre-built tools and utilities that agents can use
bedrock-agentcore: The Amazon Bedrock AgentCore runtime
bedrock-agentcore-starter-toolkit: A toolkit library providing starter templates and examples to help quickly deploy agents using using AgentCore

Run the first cell in the Doc_processor.ipynb Jupyter Notebook to retrieve the AWS Identity and Access Management (IAM) role  assigned to the current SageMaker execution environment. This is the role that the SageMaker notebook will use to interact with AWS resources, and it will be stored in the role variable.

<img width="735" height="575" alt="Agent_workshop" src="https://github.com/user-attachments/assets/5405b502-7540-4593-9650-2d0a2252b517" />


import sagemaker
role = sagemaker.get_execution_role()
role


Invoke Local Agent
Review the expense processing code
Navigate to the src/main_local.py, and see on line 23 that the Meta Llama Maverick 17B model is used. This model has 128 experts and offers best-in-class performance to cost ratio. Mixture of Experts (MoE) is an AI architecture that divides a model into several smaller and specialized sub-models. Inputs are directed to the most relevant experts for a given task.

These are the instructions that we will give to the agent. We tell the agent that their task is to process invoices or receipts to create expense reports. We provide a step-by-step procedural flow. The agent needs to first extract the text, convert currency, and check for compliance before returning a final result in JSON format.

Task: Process invoices or receipts to extract and create expense reports.

Step-by-Step Instructions:
Extract Text: Use the 'ocr' tool to extract text from the provided image.
Convert Currency: Use the 'convert_currency_to_usd' tool to convert all currencies to USD. Ensure all currencies are converted and rename "total_due" and "totalAmount" to "total".
Policy Compliance Check: Use the 'policy_compliant_check' tool to analyze each receipt for compliance with the given travel policy. Capture NON-COMPLIANT details.
Return Final Result: Provide the final result in an encoded, usable JSON format without any additional strings or markers.
Review the rest of the instructions. Notice that we tell the agent not to make assumptions or guess. We even give explicit guidelines for the agent to try a tool no more than three times.

Critical Guidelines:
Sequential Tool Usage: Use one tool at a time and wait for the result before proceeding to the next step.
Exact Result Usage: Use the exact result from the previous step as input for the next tool. Do not make assumptions or guesses.
No Simultaneous Tool Calls: Avoid calling multiple tools simultaneously.
JSON Output: Return a complete, encoded JSON without json or any additional strings.
Error Handling: Retry a tool up to 3 times in case of errors or failures. Transition directly to providing the final answer after successful tool execution.
Direct Transition: Move directly to providing the final answer after all tools have been executed.

Behavioral Expectations:
Tool Result Utilization: Use tool results to construct a comprehensive response.
No Re-queries: Avoid second-guessing or re-querying tools unnecessarily.
Currency Conversion: Always use the 'convert_currency_to_usd' tool for currency conversions.
Policy Compliance: Always use the 'policy_compliant_check' tool for policy compliance checks.
Final Response: Provide the final response only after running all the tools.

Output Requirements:
Usable JSON: Return a usable list of dictionaries in JSON format.
No Raw JSON or Scripts: Avoid returning raw JSON, function call syntax, function recommendations or Python scripts.

Agent Traits:
Helpful: Provide accurate and comprehensive responses.
Decisive: Make decisions based on tool results.
Efficient: Execute tasks in a sequential and timely manner.
See how the Strands agent is instantiated
The expense_processor function uses Agent(), the core class of the Strands SDK  to instantiate a Strands agent. The model is the previously defined Meta Llama Maverick 17B model. The agent has access to tools named ocr (for optical character recognition), convert_currency_to_usd, and policy_compliant_check. The system prompt consists of the instructions that we reviewed in the preceding section.

Invoke the agent
The agent now has the tools to process expense receipts. Go back to the Doc_processor.ipynb Jupyter Notebook. Call the run_expense_processor function using the inputs we defined for Jane Doe. If you encounter an error, run the cell again.


from src.main_local import run_expense_processor
expense_report = run_expense_processor(inputs)

The output tells us that the Strands Agent executed a sequential workflow to process expense receipts. Tools were used for OCR (optical character recognition), currency conversion, and policy compliance checking. As you scroll through and examine the output, you should also see a usable list of dictionaries in JSON format. This was defined in the output requirements. The status parameter tells us that some expenses were non-compliant. For example, the nightly rate of $235 for the hotel exceeded the $220 policy limit for Tier 1 cities.

local Strands Agent result

The expense_report is still difficult to read in this format. Use the pandas Python library to make it easier to read. Define a function named df_out that uses json_normalize  to flatten the JSON object into a tabular format with columns.

import pandas as pd

def df_out(expense_report):
    df = pd.json_normalize(expense_report)
    return df

Call df_out on the expense_report.

exp_report_sum = df_out(expense_report)
exp_report_sum

pandas_result

We see from the results that Jane has expensed $7791.71.

Run the following cell to print out exceptions.

exp_report_sum['EXCEPTIONS_SUMMARY'][0]

It looks like Jane's hotel, incidentals, and meal costs exceed the policy limit.

<img width="1121" height="480" alt="launch_2" src="https://github.com/user-attachments/assets/1a5d71f3-4a98-4f3a-a82a-1f7c8e8b9745" />

So when you deploy this app into AgentCore Runtime:

AWS runs your container.

Calls the run_expense_processor(payload) function.

That function → calls expense_processor().

Which → runs the full AI + tools pipeline.

Returns → structured JSON expense report to your endpoint caller.



exp_report_sum['Expenses'][0]

