## Technical Context

The email processing system agents are to be implemented while demonstrating Prompt Engineering skills. This is the most impotant aspect of the design
and implementation. Aside from the system being able to function we must put ephasis on the Prompt Engineering used in this project.

## Tech Stack

Use LangGraph Workflow (StateGraph)
Use LangChain Docs MCP
Use LangChain References MCP
Use LanChain framework Skills .agents\skills

- LangChain framework
- Typescript
- ChatGPT
- Jupyter Notebook using Deno Kernal (javascript) - This is the current deployment, agents should run in notebook


## Technical Objectives

This project must utilize & demonstrate aspects of **Generative AI Foundations for Text Processing**. This is a learning project and will be graded.
The following techniques of **Prompt Engineering** must be utilized and highlighted in the implementation of this project.

1. **Text-to-Label Tasks (Generative AI Classification)**. Generative AI, particularly Large Language Models (LLMs), can systematically assign specific categories or labels to text inputs without prior training by using zero-shot or few-shot prompting. This approach handles ambiguity and context better than traditional machine learning models.

2. **Aspect-Based Sentiment Classification (ABSC)**. ABSC provides a more granular understanding of text by determining the sentiment of specific attributes or components within a single statement, rather than just assigning one overall sentiment score

3. **Text-to-Text Tasks**. These are workflows where both the input and the generated output are text. LLMs are highly flexible and can perform a wide variety of these tasks simply by altering the prompt.

4. **Abstractive and Extractive Summarization**. Summarization condenses lengthy documents into shorter versions to enhance readability
. The course differentiates between two techniques: Extractive summarization pulls out the most important exact sentences directly from the original text, while Abstractive summarization generates entirely new, human-like sentences that capture the core ideas.

5. **Evaluation Metrics for AI Workflows**. To ensure your models are producing accurate and relevant outputs, you must evaluate them. Generative AI outputs are inherently varied and stochastic, requiring specific evaluation strategies and post-processing.


## Implementation Instructions for the Coding Agent

1. Text-to-Label Application: Build a zero-shot or few-shot LangChain prompt to categorize incoming emails into the six predefined Orion Tech categories (e.g., Urgent, Routine, Informational). The agent must implement strict TypeScript post-processing logic to strip away the model's conversational filler and extract only the exact categorical label.

2. ABSC Application: Implement an aspect-based sentiment prompt to analyze specific entities within an email. For example, instruct the model to separate the sentiment of the "client tone" from the "project status" to properly flag escalations.

3. Text-to-Text Application: Construct a pipeline that drafts context-aware responses for the "Urgent" and "Deadline-Driven" emails. The prompt must explicitly enforce a professional tone and mandate a specific text structure (Salutation, Body conveying next steps, and Closing).
   
4. Summarization Application: Utilize abstractive summarization to generate the "Executive Dashboard." Prompt the model to ingest the categorized emails and generate a concise, human-readable summary that condenses the inbox into a few actionable insights.
   
5. Evaluation Application: Build an automated "LLM-as-a-judge" script in TypeScript. This script must prompt a model to evaluate the AI-drafted email responses against strict rubric criteria—specifically grading them on Relevance, Clarity, and Actionability


## Email Data for the Project

Alex_emails_march_04.csv