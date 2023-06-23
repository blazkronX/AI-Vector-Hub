# AI Vector Hub

An advanced AI-powered document management and vector search platform built with Next.js and modern web technologies.

## Features

- Document vectorization and semantic search
- Multi-language support
- User authentication and authorization
- File upload and processing capabilities
- Modern UI with Radix UI components
- Real-time progress tracking
- Multi-document support (PDF, EPUB, DOCX)

## Tech Stack

- **Frontend**: Next.js 13, TypeScript, Tailwind CSS, Radix UI
- **Backend**: Node.js, Prisma ORM, Supabase
- **AI/ML**: LangChain, TikToken
- **Authentication**: NextAuth.js
- **Internationalization**: Next-i18Next

## Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   yarn install
   ```
3. Copy `.env.sample` to `.env` and configure your environment variables
4. Run the development server:
   ```bash
   yarn dev
   ```

The application will be available at `http://localhost:3000`

## Project Structure

- `/components`: Reusable UI components
- `/pages`: Next.js pages
- `/lib`: Utility functions
- `/prisma`: Database schema and migrations
- `/public`: Static assets
- `/styles`: Global styles and Tailwind configuration
- `/types`: TypeScript type definitions
- `/utils`: Helper functions

## Development

### Prerequisites

- Node.js 16+
- Yarn
- Docker (optional, for production)

### Docker Setup

1. Build the Docker image:
   ```bash
   docker-compose build
   ```
2. Run the containers:
   ```bash
   docker-compose up
   ```
