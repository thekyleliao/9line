# Medevac Scenario Generator

This is a training tool for generating realistic 9-line medevac scenarios using Google's Generative AI. It is designed to help military personnel and first responders practice and improve their medevac request procedures.

The live application is available at: [https://9line.vercel.app/](https://9line.vercel.app/)

## Features

- **Realistic Scenarios:** Generates dynamic and challenging medevac scenarios.
- **AI-Powered:** Uses Google's Gemini 2.0 Flash model to create content based on provided PDF training documents.
- **Customizable Context:** Allows users to add specific context to tailor the generated scenario.
- **9-Line Cheatsheet:** Automatically generates a 9-line medevac request based on the scenario for practice and comparison.
- **Interactive Training:** Provides instructions for users to call a phone number and practice their 9-line delivery with an AI agent.
- **Reference Materials:** Includes quick-reference images for the 9-line format and the NATO phonetic alphabet.

## How It Works

The application is built with Next.js and uses a backend API route to communicate with the Google Generative AI API.

1.  The user provides optional context and clicks "Generate New Scenario".
2.  The frontend sends a request to the `/api/chat` endpoint with `type: 'scenario'`.
3.  The backend API route reads two local PDF files (`public/file1.pdf` and `public/file2.pdf`) which contain medevac training information.
4.  It constructs a detailed prompt and sends it, along with the PDF data, to the Google Gemini model.
5.  The model returns a realistic medevac scenario, which is displayed to the user.
6.  The frontend then makes a second request to the same endpoint with `type: 'cheatsheet'`, including the generated scenario.
7.  The backend sends another request to the Gemini model to generate a 9-line medevac request based on the scenario.
8.  The 9-line "cheatsheet" is displayed, and the user can compare it with their own and use it for practice.

## Getting Started

To run this project locally, follow these steps:

### Prerequisites

- [Node.js](https://nodejs.org/en/) (version 20 or later)
- `npm`, `yarn`, or `pnpm`

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    # or
    pnpm install
    ```

3.  **Set up environment variables:**

    You will need a Google Generative AI API key. You can get one from the [Google AI Studio](https://aistudio.google.com/app/apikey).

    Create a new file named `.env.local` in the root of the project and add your API key:

    ```env
    API_KEY=your_google_api_key_here
    ```

4.  **Run the development server:**
    ```bash
    npm run dev
    ```

The application should now be running at [http://localhost:3000](http://localhost:3000).

## Usage

1.  Open the application in your browser.
2.  Optionally, enter any additional context you want to include in the scenario in the text area.
3.  Click the "Generate New Scenario" button.
4.  The application will display the generated scenario.
5.  Review the scenario and formulate your own 9-line medevac request.
6.  Click "View 9-Line Format" to see the AI-generated cheatsheet and compare it with yours.
7.  Follow the training instructions to practice the call.

## Technology Stack

- **Framework:** [Next.js](https://nextjs.org/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **AI:** [Google Generative AI (Gemini)](https://ai.google.dev/)
- **PDF Parsing:** [pdfjs-dist](https://mozilla.github.io/pdf.js/) (used implicitly by the AI library for context)
