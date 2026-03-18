# Pennywise – Full-Stack Contributions

Pennywise is a financial education platform designed to help users learn through articles, quizzes, saved content, and an interactive chatbot experience.

This repository summarizes my technical contributions to the project across backend setup, authentication, full-stack integration, product features, and database architecture.

## Original Project

Pennywise was developed as a collaborative project.  
Original repository: https://github.com/avnig05/pennywise

![Quiz Feature](images/landing_page.png)

## My Contributions

### 1) Initial project setup and full-stack integration
- Set up the initial monorepo structure for the project
- Bootstrapped the FastAPI backend
- Connected the backend with the frontend to establish the initial application flow

### 2) Google Authentication
- Implemented Google Authentication so users could register and sign in securely
- Integrated authentication into the product flow to support personalized and persistent features

### 3) Article quizzes
- Built quiz functionality inside article pages so users could practice the topic they had just read
- Implemented quiz evaluation logic showing correct answers, incorrect answers, and total score
- Added quiz regeneration functionality so users could generate a new quiz for the same topic

### 4) Saved articles feature
- Implemented the `/saved` page where users can store and revisit favorite articles
- Connected the feature to authenticated user state and persistence

### 5) Chat persistence architecture with Supabase
- Designed and implemented the database structure for persistent chatbot conversations
- Modeled the relationship between users, chats, and messages/questions
- Supported multiple chats per user, including creating, deleting, and retrieving chat sessions
- Stored message history with role-based structure (`user` and `assistant`) so conversations remained persistent across sessions

## Technical Breakdown

My work focused on both product-facing features and backend architecture.

A key part of my contribution was helping establish the initial full-stack setup of the product and implementing persistent user-specific functionality. This included authentication, saved content, quiz interactions, and the data model required to support long-lived chatbot conversations.

## Chat Data Model

The persistent chatbot architecture was designed around the following structure:

- `user_id`: identifies each authenticated user
- each user can own multiple chats, identified by `chat_id`
- each chat contains multiple stored messages/questions
- each stored message includes:
  - `question_id`
  - `role` (`user` or `assistant`)
  - message content

This model made it possible to:
- persist conversations across sessions
- support multiple independent chat threads per user
- retrieve and manage chat history cleanly
- maintain clear ownership of data for each authenticated user

## Key Learnings

Through Pennywise, I gained hands-on experience with:
- setting up and integrating a full-stack application from an early stage
- backend/frontend communication using FastAPI
- implementing authentication flows
- building interactive product features for real users
- designing persistent database structures for chatbot systems

## Evidence of Contribution
- Original repository: https://github.com/avnig05/pennywise
- My commits / pull requests: https://github.com/avnig05/pennywise/commits/main/?author=alxxsooro
- Live project: https://pennywise-gilt.vercel.app/
