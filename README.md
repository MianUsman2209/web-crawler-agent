📰 Crawl4AI / Streamlit News Scraper + Summarizer

A Streamlit-based AI web app that scrapes news articles from any website, extracts metadata (title, author, publish date, tags, text), summarizes content using a local transformer model (BART), and builds semantic embeddings for local retrieval — all without needing any OpenAI API key.

Features:

🌐 Scrape single pages or crawl entire news sites

🧠 Summarize articles using facebook/bart-large-cnn

💾 Save data in JSON & CSV formats

🔍 Local retrieval agent using Sentence Transformers (all-MiniLM-L6-v2)

💬 Query stored articles and get relevant results

🚀 100% local and Colab-friendly (uses pyngrok for Streamlit tunneling)

🧰 Built with: Streamlit, BeautifulSoup, transformers, sentence-transformers, crawl4ai, newspaper3k

How to run in Google Colab:

!pip install streamlit pyngrok newspaper3k beautifulsoup4 requests sentence-transformers transformers crawl4ai
from pyngrok import ngrok
public_url = ngrok.connect(8501)
print(public_url)
!streamlit run app.py &
