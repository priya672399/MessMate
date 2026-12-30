# MessMate
Smart Mess Feedback Analyzer – ANITS
MessMate — Mess Feedback Analyzer

Run locally


Extract the ZIP.

Open index.html in a modern browser.

Review the fictional sample responses.

Submit a test response and observe the category/sentiment dashboard.

Filter the list by topic.


Honest implementation status

This is a front-end learning prototype. It runs in the browser and uses fictional sample feedback. It does not use AWS, does not connect to a college mess, does not store data on a server, and does not use a trained AI model. Sentiment classification is a simple keyword-based demonstration.


Do not describe it as deployed on AWS or as AI-powered in a submission. Only claim AWS services after an eligible project owner has actually implemented and tested them.


Suggested production architecture (proposal only; not implemented)


Frontend hosting: AWS Amplify Hosting or Amazon S3 static website hosting

API: Amazon API Gateway + AWS Lambda

Database: Amazon DynamoDB

Optional analysis: a separately evaluated text-classification service, with clear disclosure and human review


A real system needs consent, privacy safeguards, access controls, a retention policy, abuse prevention, and permission from the institution before collecting student feedback.


60–90 second demo narration

"Hello, this is MessMate, a concept for making campus dining feedback easier to understand. Students can share comments under topics such as food quality, cleanliness, service, and menu variety. The dashboard summarizes sample responses into positive, neutral, and negative categories, helping a mess team notice recurring themes. I can submit a new example and see the summary update, then filter comments by topic. This version is a browser-based prototype using fictional data and a simple keyword-based sentiment rule. It is not connected to AWS or a real campus system yet. A future production version could use a hosted frontend, API Gateway and Lambda for application logic, and DynamoDB for feedback storage, with appropriate consent and privacy protections. Thank you."


Suggested project description

MessMate is a student concept that organizes campus dining feedback by topic and provides a simple sentiment overview. It demonstrates how feedback can be submitted, categorized, filtered, and summarized in one dashboard. The current prototype uses fictional data and local browser logic. Cloud hosting, persistent storage, and any advanced text analysis are proposed future improvements, not completed features.

