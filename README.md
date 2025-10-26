##AI-Powered Dynamic Prompt Generator

Overview

A good prompt leads to a good output .Normally it takes long hours and brainstorming to draft a meaningful prompt .This n8n workflow is a sophisticated AI-powered system designed to dynamically generate structured prompts for users just in five minutes based on an initial idea or topic. It moves beyond static, one-shot prompt generation by engaging in a guided, conversational process to refine the user's initial input into a highly effective, contextually rich prompt.
This tool is ideal for content creators, researchers, and anyone needing high-quality, iterative prompt generation by leveraging the power of large language models (LLMs).

Features

•	Dynamic Questioning: The AI identifies information gaps in the initial user idea and generates a set of clarifying follow-up questions.
•	Iterative Refinement: Integrates user answers to clarifying questions into the prompt's context.
•	Structured Output: Generates a well-formatted and actionable final prompt ready for use with any external AI model.
•	Scalable & Flexible: Built on n8n, allowing easy integration with other tools (e.g., Slack, Email, databases).

Workflow Visualization

<img width="1332" height="590" alt="AI Prompt Generator" src="https://github.com/user-attachments/assets/08307933-1507-4d24-933a-07bb4deb94a6" />


Setup Instructions

To get this workflow running in your n8n instance, you primarily need to set up the necessary credentials and ensure the input method is working correctly.
1. Credentials Setup
The workflow relies heavily on the Google Gemini model.
•	Google Gemini Credential: You must configure a Google Gemini credential in n8n.
1.	Obtain an API Key from the Google AI developer site.
2.	In n8n, go to Settings > Credentials and add a new credential for Google Gemini.
3.	Paste your API Key and save the credential.
4.	Apply this credential to all Google Gemini nodes within the workflow (e.g., "Generate Relevant Questions" and "Prompt Generator System").
2. Input Method Configuration
The workflow begins with an input node (A form Trigger).
•	"On form submission" Node: This node is responsible for receiving the user's initial idea.
o	If using a Webhook Trigger, ensure you copy the unique URL and paste it into the submission settings of your external form (e.g., a Google Form or a custom application).

4. Execution
5. 
•	Test: Run the preceding nodes in test mode to ensure the data is flowing correctly before running the entire workflow end-to-end.
•	Activate: Once all red error markers are resolved and testing is complete, click the Activate button in the top right to make the workflow live.

Node Details and Functionality

The workflow is broken down into four conceptual stages: Initiation, Question Generation, Refinement, and Final Generation.
Node Name (Block)	Type of Node	Primary Function	Key Configuration

On form submission	Trigger Node	Initiates the workflow upon receiving user input (the initial raw idea).	Configured Webhook URL or specific Form ID.

Generate Relevant Questions	Google Gemini	Analyzes the initial input and generates a structured list of clarifying questions.	Uses a system prompt to enforce question formatting. 
Model: gemini-2.5-flash-preview-09-2025.
Split Questions	Split In Batches	Separates the list of questions into individual items, allowing the workflow to process and ask them one-by-one .	Batch size determined by desired interaction flow.
Ask question from the user	Custom Node / External Tool	(Implied) Sends the generated questions to the user (e.g., via email, chat, or back to the form).	Form submission required no further integration 

Loop Questions	Loop Node	Manages the iterative conversation flow, ensuring the user is prompted until all necessary details are gathered.	Connects to the user's response handler and feeds context back into the next AI call.
Merge User/Intent	Merge Node	Combines the original user prompt, the questions asked, and the detailed answers provided by the user into a single context object.	Merge by combining all items to create one comprehensive text block.

Prompt Generator System	Google Gemini	The final step. Takes the comprehensive context object and generates the polished, detailed prompt.	Uses a final system prompt (e.g., "Act as a prompt engineer...") to define the final output structure.
Sending the Prompt to User	External Tool	Delivers the final generated prompt back to the user via their preferred method.	Configured to send the output of the final Gemini node (the prompt text).

Creator : imashraf787@gmail.com

