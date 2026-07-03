# CapstoneProject
Title: Enterprise Expense Approval Agent with Human-in-the-Loop and Observability
Subtitle: An AI-powered solution to streamline corporate expense management, built with Google's Agent Development Kit (ADK).
Track: Agents for Business
________________________________________
1. Project Overview & Problem Statement
Managing employee expenses is a common but time-consuming task in many organizations. The process often involves manual data entry, chasing approvals, and a lack of real-time visibility, which can lead to delays and frustration. This project aims to address these challenges by developing an intelligent expense approval agent. This agent automates the submission, tracking, and approval of expenses, providing a faster, more transparent, and efficient workflow. It showcases how AI agents can be practically applied to solve a real-world business problem.
2. Solution Architecture & Technical Implementation
The core of this solution is an agent built using Google's Agent Development Kit (ADK). The agent is equipped with a set of custom tools that define its capabilities:
1.	submit_expense: Allows an employee to submit a new expense with details like amount, category, and description.
2.	get_pending_expenses: Retrieves a list of all expenses awaiting manager approval.
3.	approve_expense: Enables a manager to approve a pending expense.
The agent's behavior is governed by a clear system_instruction, which directs it to act as an expense approval assistant.
Key Architectural Features:
•	Human-in-the-Loop (HITL): The agent does not make final decisions autonomously. It facilitates the process, but the critical "approve" action requires a human manager to explicitly confirm, ensuring appropriate oversight.
•	Observability: A built-in audit log meticulously tracks every action (submission, approval, etc.) with timestamps. This provides a clear, non-repudiable trail for compliance and debugging, demonstrating the application of course concepts on agent quality.
•	Memory: The agent utilizes in-memory storage to maintain context within a session. It can remember the last expense it processed, as demonstrated in the interaction, showcasing context engineering.
•	Modular Design: The code separates the core database logic, tool definitions, and agent configuration, making it maintainable and extensible.
3. Agent Interaction & Demonstration
The following conversation demonstrates the agent's workflow:
•	User: Submit a $150 expense for office supplies. Requester is Alice.
•	Agent: Expense #1 submitted for $150 (office supplies) by Alice. Waiting for manager approval. (The agent uses the submit_expense tool and logs the action).
•	User: Show me pending expenses.
•	Agent: Pending expenses: #1: $150 - office supplies (office supplies) requested by Alice (The agent uses the get_pending_expenses tool to retrieve and display the list).
•	User: Approve expense #1. Approver is Bob.
•	Agent: Expense #1 approved by Bob at 2026-07-03T10:30:15.123456. (The agent uses the approve_expense tool, logs the approval, and confirms the action).
•	User: What was the last expense I approved?
•	Agent: The last expense you approved was #1 for $150, which was for office supplies and requested by Alice. (The agent recalls the context from the session's memory).
4. Conclusion & Future Work
This project demonstrates how to move beyond a simple prototype to build a robust, enterprise-ready AI agent. By integrating concepts like human-in-the-loop and observability, it creates a trustworthy and practical system for automating a core business process.
Future enhancements could include:
•	Integrating a persistent database for long-term memory and multi-session recall.
•	Adding a user interface (e.g., a web app) for a more seamless experience.
•	Implementing more complex approval workflows (e.g., multi-level approvals based on expense amount).
•	Deploying the agent to a cloud platform for scalable, 24/7 availability.
This project serves as a portfolio-ready example of applying modern AI agent techniques to solve meaningful business problems.
