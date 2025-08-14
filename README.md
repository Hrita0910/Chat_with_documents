# Conversational PDF Chatbot

A powerful web-based application that allows you to upload PDF documents and chat with them using Google's Gemini AI. The application processes your PDFs, extracts text content, and enables you to ask questions about the documents in a conversational interface.

## Features

### 📄 Document Management
- **Multi-PDF Upload**: Upload multiple PDF files simultaneously via drag-and-drop or file selection
- **PDF Preview**: View uploaded PDFs with highlighting of relevant sections
- **Text Extraction**: Automatic text extraction and chunking for efficient processing

### 💬 Intelligent Chat Interface
- **Conversational AI**: Ask questions about your documents in natural language
- **Multi-language Support**: Chat in English, Bengali, and Hindi
- **Voice Input**: Speak your questions using voice recognition
- **Text-to-Speech**: Listen to AI responses with built-in speech synthesis
- **Source Highlighting**: Click to view and highlight relevant document sections

### 📚 Advanced Features
- **Document Summarization**: Generate comprehensive summaries of your PDFs
- **Chat History**: Save and restore previous conversations
- **Smart Retrieval**: AI-powered relevant content retrieval from documents
- **Real-time Processing**: Live document processing with status updates

## Setup Instructions

### Prerequisites
- Modern web browser with JavaScript enabled
- Internet connection for AI processing
- Google AI Studio API key

### Getting Started

1. **Get Your API Key**:
   - Visit [Google AI Studio](https://aistudio.google.com/)
   - Sign in with your Google account
   - Generate an API key for the Gemini AI model

2. **Configure the Application**:
   - Open the HTML file in a text editor
   - Find the line: `const apiKey = "";`
   - Replace the empty string with your API key: `const apiKey = "YOUR_API_KEY_HERE";`

3. **Run the Application**:
   - Save the file as `index.html`
   - Open it in your web browser
   - Start uploading PDFs and chatting!

## How to Use

### Uploading Documents
1. **Drag and Drop**: Simply drag PDF files onto the upload area
2. **File Selection**: Click the upload area to select files from your computer
3. **Processing**: Wait for the documents to be processed (you'll see a progress indicator)

### Chatting with Documents
1. **Ask Questions**: Type questions about your documents in the chat input
2. **Voice Input**: Click the microphone button to speak your questions
3. **Language Selection**: Click the language button (EN/BN/HI) to change the interface language
4. **View Sources**: Click the highlight button next to responses to see source material

### Managing Conversations
- **Save Chats**: Click "Save" to preserve your conversation
- **New Chat**: Start fresh conversations while keeping your documents loaded
- **Chat History**: Access previously saved conversations from the sidebar

## Supported Languages

- **English (EN)**: Default language for interface and responses
- **Bengali (BN)**: Full support for Bengali language questions and responses  
- **Hindi (HI)**: Complete Hindi language support

## Technical Details

### Architecture
- **Frontend**: Pure HTML5, CSS3, and JavaScript
- **PDF Processing**: PDF.js library for client-side PDF text extraction
- **AI Integration**: Google Gemini 2.5 Flash API for natural language processing
- **Styling**: Tailwind CSS for responsive design

### Key Technologies
- **PDF.js**: Client-side PDF reading and text extraction
- **Web Speech API**: Voice recognition and text-to-speech functionality
- **Gemini AI**: Advanced language model for document understanding
- **Local Storage**: Browser-based chat history management

### Security & Privacy
- **Client-Side Processing**: PDFs are processed entirely in your browser
- **No File Upload**: Documents never leave your device
- **API Communication**: Only processed text chunks are sent to Google's AI service

## Troubleshooting

### Common Issues

**"Error connecting to the AI service"**
- Check your API key configuration
- Verify internet connection
- Ensure the API key has proper permissions

**PDF not loading**
- Ensure the file is a valid PDF
- Try with a smaller PDF file
- Check browser console for detailed errors

**Voice recognition not working**
- Grant microphone permissions
- Use HTTPS (required for speech recognition)
- Check browser compatibility

### Performance Tips
- **Large Documents**: Break very large PDFs into smaller sections
- **Multiple Files**: Upload related documents together for better context
- **Browser Memory**: Refresh the page if processing many large files

## API Configuration

### Google AI Studio Setup
```javascript
// Replace this line in the HTML file:
const apiKey = "YOUR_GEMINI_API_KEY_HERE";

// The API endpoint is already configured:
const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
```

### Rate Limits
- Google AI Studio has usage limits based on your plan
- Monitor your usage in the Google AI Studio dashboard
