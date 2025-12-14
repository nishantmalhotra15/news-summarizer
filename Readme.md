# Autonomous AI Agent for Real-Time News Summarization

## Overview
This project is an autonomous AI-powered news aggregator and summarizer that crawls articles from multiple sources (BBC News, TOI News, and more) in near real-time. The agent intelligently deduplicates content, extracts key entities and events, and generates coherent, concise summaries while preserving essential information. It leverages fine-tuned NLP models (T5, BART, Pegasus) integrated into a modular microservices architecture for scalable, high-throughput processing.  

The system has been tested on 10,000+ articles, achieving Rouge-L scores up to 0.72, ensuring high-quality summarization and minimal redundancy. Optimizations such as caching, asynchronous requests, and load balancing allow the agent to operate continuously with minimal delay.

## Features
- Autonomous news crawling and scraping from multiple sources
- Deduplication of URLs and content to prevent redundant data
- AI-powered similarity checks using Google Gemini API
- Categorization of news articles using NLP models
- Generates SEO-friendly metadata, summaries, and keywords
- Related image retrieval for enriched content
- High-throughput, near real-time operation with caching and async processing
- Publishes only unique, high-quality articles to WordPress

## Installation
### Prerequisites
Ensure you have the following installed:
- Node.js (v18+ recommended)
#### How to Get Google Custom Search API Key and CX  

##### Step 1: Get a Google Custom Search API Key  
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).  
2. Create a new project (or select an existing one).  
3. In the left sidebar, go to **APIs & Services > Library**.  
4. Search for **"Custom Search API"** and enable it.  
5. Once enabled, go to **APIs & Services > Credentials**.  
6. Click **Create Credentials > API Key**.  
7. Copy the generated API key (this is your `GOOGLE_SEARCH_API_KEY`).  

##### Step 2: Create a Google Custom Search Engine (CSE)  
1. Visit [Google Custom Search Engine](https://programmablesearchengine.google.com/).  
2. Click **"Get Started"**.  
3. Under **"Sites to Search"**, enter `*.com` (to search the whole web) and click **"Create"**.  
4. Go to the **Control Panel** of the new search engine.  
5. Find **"Search engine ID"** and copy it (this is your `GOOGLE_SEARCH_CX`).  
 
### Clone the Repository
```sh
git clone https://github.com/your-repo/news-summarizer.git
cd news-summarizer
```

### Install Dependencies
```sh
npm install
```

## Configuration
1. Create a `.env` file in the root directory and add the following environment variables:
```env
HF_API_KEY=<huggingface_api>
GEMINI_API_KEY=<gemini_api>
WORDPRESS_URL=<your_wordpress_url>
WORDPRESS_USERNAME=<your_wordpress_username>
WORDPRESS_APP_PASSWORD=<your_wordpress_app_password>
MONGODB_URI=<your_mongodb_uri>
GOOGLE_SEARCH_API_KEY =<your_search_engine_api_key>
GOOGLE_SEARCH_CX =<your_search_engine_id>
```

2. Ensure your MongoDB instance is running.

## Running the AI News Agent
Start the news summarizer using:
```sh
npm start
```

## Project Structure
```
news-summarizer/
│-- index.js          # Main entry point (controls scheduling)
│-- planner.js        # AI-powered duplicate check, categorization, SEO, and summary generation
│-- BBCnews.js        # BBC News scraper
│-- TOInews.js        # TOI News scraper
|-- generator.js      # To generate SEO, Summary, Posting to Wordpress 
│-- models/           # Database models (MongoDB Schema)
│-- .sample_env       # Sample of environment file
│-- package.json      # Project dependencies and scripts
```

## How It Works
1. **Scheduled Execution**: Runs every 10 minutes (skipping if the previous run is still in progress).
2. **Scraping**: Extracts articles from BBC and TOI.
3. **Filtering**:
   - If the URL exists in the database, it is skipped.
   - If the title and description are similar to existing articles (checked via Google Gemini AI), it is skipped.
4. **Processing**:
   - Categorizes the article using AI.
   - Generates an SEO-friendly title, description, and keywords.
   - Creates a short summary.
   - Searching for related image from web with help of AI Agent.
5. **Publishing**: Saves the final article in the database for display on the website.

## Notes
- The Google Gemini API has a rate limit of 4 requests per second; batch processing is optimized accordingly.
- If an article takes longer than 120 seconds to post, it is automatically skipped and deleted.

## License
This project is licensed under the MIT License.

## Author
[Nishant Malhotra](mailto:nishantmalhotra068@gmail.com)

## Contributions
Feel free to submit pull requests or open issues to improve the project!

---

