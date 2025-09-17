Claude Joke Bot for Telegram

A simple, serverless Telegram bot that tells you a unique, AI-generated joke on command. This project is powered by the Anthropic Claude 3 Haiku API and is designed for easy, free deployment on Vercel.

Features

/joke command: Get a fresh, family-friendly joke anytime.

AI-Powered: Jokes are generated in real-time by Anthropic's powerful Claude 3 Haiku model.

Serverless: Built to run on Vercel's serverless functions, meaning you don't need a dedicated server.

Secure: Handles API keys and tokens securely using environment variables.

Asynchronous: Uses modern Python libraries for efficient, non-blocking I/O.

Demo Interaction
code
Code
download
content_copy
expand_less

You: /joke

Bot: On it! Thinking of a funny one for you...

Bot: Why did the scarecrow win an award? Because he was outstanding in his field!
Tech Stack

Python 3.9+

python-telegram-bot: The library for interacting with the Telegram Bot API.

anthropic: The official Python client for the Anthropic (Claude) API.

Flask: A micro web framework to handle webhook requests from Telegram.

Vercel: The platform for serverless deployment.

Getting Started

Follow these instructions to get a copy of the project up and running for local setup and deployment.

1. Prerequisites

A Telegram Bot Token. Get one by talking to the @BotFather on Telegram.

An Anthropic API Key. Get one from the Anthropic Console.

A Vercel Account. Sign up for a free account at vercel.com.

Git installed on your local machine.

2. Local Setup

First, clone the repository to your local machine:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
git clone https://github.com/your-username/claude-joke-bot.git
cd claude-joke-bot

Next, it is highly recommended to create a virtual environment:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
# For macOS/Linux
python3 -m venv venv
source venv/bin/activate

# For Windows
python -m venv venv
.\venv\Scripts\activate

Install the required Python dependencies:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
pip install -r requirements.txt
3. Environment Variables (Security)

This project uses a .env file for local development to keep your API keys secure.

Create a .env file by making a copy of the example template:

code
Bash
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
cp .env.example .env

Edit the .env file and add your secret keys:

code
Code
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
TELEGRAM_BOT_TOKEN="12345:ABC-DEF12345..."
ANTHROPIC_API_KEY="sk-ant-api03-..."

IMPORTANT: The .env file contains your secrets and should never be committed to Git. The included .gitignore file is already configured to ignore it.

Deployment to Vercel

This bot is designed to be deployed as a serverless function on Vercel.

Step 1: Push to a Git Repository

Create a new repository on GitHub, GitLab, or Bitbucket and push your code.

Step 2: Import Project on Vercel

Log in to your Vercel dashboard.

Click "Add New..." -> "Project".

Import the Git repository you just created. Vercel will automatically detect the Python environment using the vercel.json and requirements.txt files.

Step 3: Configure Environment Variables

In your Vercel project dashboard, navigate to Settings -> Environment Variables. Add the following two variables:

TELEGRAM_BOT_TOKEN: Your token from BotFather.

ANTHROPIC_API_KEY: Your key from Anthropic.

Step 4: Deploy

Go to the "Deployments" tab and trigger a new deployment to apply the environment variables.

Step 5: Set the Webhook (Critical One-Time Step)

After the deployment is successful, Vercel will provide you with a production URL (e.g., your-project-name.vercel.app).

You must tell Telegram to send bot updates to this URL. To do this, simply visit the /set_webhook endpoint in your browser:

code
Code
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
https://your-project-name.vercel.app/set_webhook

You should see a confirmation message in your browser. Your bot is now live and ready to tell jokes!

Project Structure
code
Code
download
content_copy
expand_less
IGNORE_WHEN_COPYING_START
IGNORE_WHEN_COPYING_END
.
├── .gitignore         # Tells Git to ignore files like .env
├── bot.py             # The main Flask application and bot logic
├── requirements.txt   # A list of Python dependencies
├── vercel.json        # Configuration file for Vercel deployment
└── .env.example       # A template for your environment variables
License

This project is licensed under the MIT License. See the LICENSE file for details.
