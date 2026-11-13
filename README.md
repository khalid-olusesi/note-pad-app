KhalNote

KhalNote is a full-stack note-taking application designed to help users capture, organize, manage, and interact with their notes. It combines traditional note-taking functionality with AI-powered features to make information easier to manage and retrieve.

Live Demo: https://note-pad-app-nu.vercel.app

Features

Note Management: Create, edit, and delete notes.

Tags as Folders: Organize notes using tags that function as folders.

Real-time Search: Quickly find notes using search.

AI-Powered Chat: Interact with your notes through AI-powered conversations.

Reminders: Set reminders to keep track of important notes.

Favorites: Save frequently accessed notes for quick retrieval.

Trash Recovery: Recover deleted notes within a 30-day period.

Data Management: Export and import application data.

Rich Text Editing: Write and format notes using a rich text editor.

Settings: Manage application preferences.

Tech Stack

Framework: Next.js

Frontend: React

Language: TypeScript

Styling: Tailwind CSS

UI Components: shadcn/ui

Backend: Convex

Rich Text Editor: Tiptap

Form Management: React Hook Form

Validation: Zod

Notifications: Sonner

Getting Started

Prerequisites

Node.js

npm

A Convex account

Installation

1. Clone the repository

git clone https://github.com/khalid-olusesi/note-pad-app.git
cd note-pad-app

2. Install dependencies

npm install

3. Configure environment variables

Create a .env.local file in the project root and configure your Convex deployment URL:

NEXT_PUBLIC_CONVEX_URL=your_convex_deployment_url

4. Start Convex development

npx convex dev

5. Start the development server

npm run dev

Open http://localhost:3000 in your browser.

Project Structure

The application separates its frontend components, backend functionality, and supporting utilities to keep the codebase organized and maintainable.

Future Improvements

Improve AI-powered note retrieval and interaction.

Expand note organization capabilities.

Improve application performance.

Introduce additional productivity features.

Author

Khalid Olusesi

GitHub: https://github.com/khalid-olusesi

LinkedIn: https://linkedin.com/in/olusesi-khalid-931a44347