# StudyBuddy (SDG 4: Quality Education)

An AI-powered learning assistant built on the Botpress platform using prompt-based agent instructions. StudyBuddy helps college students understand academic topics, plan their exam preparation and test their knowledge through quizzes. The current prototype uses uploaded Operating Systems study notes as its knowledge source.

## Main features

- **Ask a doubt:** Explains topics covered in the uploaded Operating Systems notes using simple language and an example.
- **Make a study plan:** Collects the subject, examination date and available daily study hours, then creates a day-wise study plan.
- **Take a quiz:** Conducts a five-question multiple-choice quiz, one question at a time, and explains the answers.
- **Score and revision advice:** Shows the final quiz score, identifies a weak area and suggests topics for revision.
- **Knowledge-based answers:** If a topic is not covered in the supplied notes, the agent says so instead of inventing an answer.

## Agent instructions

- Introduce yourself as StudyBuddy and offer three options: Ask a doubt, Make a study plan, or Take a quiz.
- For academic doubts, use the uploaded Operating Systems notes. Explain covered topics in simple language and give an example where appropriate.
- If the requested topic is not covered in the knowledge base, clearly tell the student that it is not covered. Do not invent facts.
- For a study plan, ask for the subject, exam date and available study hours per day. Do not ask again for details the student has already provided.
- For a quiz, ask the student for a topic and conduct five multiple-choice questions one at a time. Explain the correct answer after each response.
- At the end of the quiz, display the score, mention the weak area and suggest what to revise.
- Help students understand concepts; do not present answers as work to submit as their own.
- Be friendly, clear and concise, and respond in the student's language where possible.

## Knowledge source

- Uploaded Operating Systems study notes added to the StudyBuddy Botpress Knowledge Base.

## Current limitations

- The current prototype displays the quiz score and revision advice at the end of the quiz.
- Automatic long-term storage of quiz results and student progress tracking are not included in the current working prototype.
- The current knowledge base is focused on Operating Systems. Answers about topics outside the supplied notes may not be available.
- StudyBuddy is a learning-support assistant; students should verify important academic information with their course material and teachers.

## Setup

1. Sign in to [Botpress](https://botpress.com/) and open Botpress Studio.
2. Create or open the StudyBuddy AI agent.
3. Add the Operating Systems study notes to the agent's Knowledge Base.
4. Configure the agent with the instructions described in the **Agent instructions** section above.
5. Test the three activities in the Botpress Preview interface: Ask a doubt, Make a study plan and Take a quiz.
6. Publish the agent and test the public Webchat link.

## Live application

StudyBuddy Webchat:  
https://vdk-viber-runtime-prod.bot.botpress.host/edge/?botId=5e798028-8c24-48f3-b1d3-8a39ebd367a8

## Source code

GitHub repository: **Add your public GitHub repository link here.**

If you upload project files to GitHub, include this README and any project materials that you are permitted to share. Do not upload API keys, passwords or private credentials.

## Future improvements

- Add secure storage of quiz results and student progress tracking.
- Support more subjects by adding verified study material to the Knowledge Base.
- Provide personalised revision suggestions based on previous quiz performance.
- Add multilingual support and improve accessibility.
- Develop a mobile-friendly interface.

## Project information

- **Project:** StudyBuddy
- **SDG:** SDG 4 – Quality Education
- **Platform:** Botpress
- **Project author:** Atharv Bhanudas Khanaj
