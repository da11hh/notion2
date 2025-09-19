# Notion1 - Simple Note Taking Application

## Overview
Notion1 is a simple, clean note-taking web application inspired by Notion. This project was created from an empty imported GitHub repository and provides basic note management functionality with a modern, responsive interface.

## Recent Changes (September 19, 2025)
- Initial project setup with Node.js/Express backend
- Created frontend with vanilla HTML/CSS/JavaScript
- Implemented basic CRUD operations for notes
- Configured for Replit environment with proper host settings
- Set up deployment configuration for autoscale

## Project Architecture

### Backend (server.js)
- **Framework**: Express.js with Node.js
- **Security**: Helmet for security headers, CORS enabled for cross-origin requests
- **Storage**: In-memory storage (notes array) for simplicity
- **API Endpoints**:
  - `GET /api/notes` - Retrieve all notes
  - `POST /api/notes` - Create a new note
  - `PUT /api/notes/:id` - Update an existing note
  - `DELETE /api/notes/:id` - Delete a note
- **Static Files**: Serves frontend files from `/public` directory
- **Cache Control**: Disabled caching for development (required for Replit environment)

### Frontend (public/)
- **Structure**: Single-page application with sidebar navigation
- **Technology**: Vanilla HTML, CSS, and JavaScript (no external frameworks)
- **Features**:
  - Note list sidebar with preview
  - Rich text editor area
  - Auto-save functionality
  - Real-time save status indicators
  - Responsive design for mobile devices

### Configuration
- **Port**: 5000 (required for Replit frontend)
- **Host**: 0.0.0.0 (required for Replit proxy compatibility)
- **Deployment**: Configured for autoscale deployment
- **Workflow**: Runs `npm start` to start the Express server

## Key Features
1. **Create Notes**: Click "New Note" to create a new note
2. **Edit Notes**: Click on any note in the sidebar to edit
3. **Auto-save**: Changes are automatically saved after 1 second of inactivity
4. **Delete Notes**: Use the delete button in the editor
5. **Search/Preview**: Notes show title and content preview in sidebar

## Development
- The application runs on port 5000 as required by Replit
- CORS and host verification are properly configured for the Replit proxy environment
- Cache control is disabled to ensure updates are visible immediately

## Deployment
- Configured for autoscale deployment (suitable for stateless web applications)
- Uses production-ready Express server
- No build step required (vanilla JavaScript/CSS/HTML)

## File Structure
```
├── server.js              # Express server and API routes
├── package.json           # Node.js dependencies and scripts
├── public/
│   ├── index.html         # Main HTML structure
│   ├── styles.css         # CSS styling
│   └── app.js            # Frontend JavaScript application
└── replit.md             # Project documentation
```