# 🔍 Netcarshow Scraper

A Node.js web scraper that collects structured car data from [netcarshow.com](https://www.netcarshow.com) at scale. Extracts make, model, year, specs, and image URLs into clean JSON output.

## 🛠️ Tech Stack

- Node.js
- Cheerio (HTML parsing)
- Axios (HTTP requests)
- JSON output

## 📁 Project Structure

```
netcarshow-scraper/
├── scraper.js       # Main scraper logic
├── package.json     # Dependencies
└── README.md
```

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/netcarshow-scraper.git
   cd netcarshow-scraper
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the scraper:
   ```bash
   node scraper.js
   ```

Output will be saved as `cars.json` in the project root.

## ⚙️ What It Collects

- Car make & model
- Production year
- Engine specs
- Image URLs
- Page URL (source reference)

## 💡 What I Learned

- Web scraping with Node.js (Axios + Cheerio)
- Parsing and navigating HTML DOM structures programmatically
- Rate limiting and polite scraping practices
- Structuring and exporting large datasets as JSON

## ⚠️ Disclaimer

This scraper is built for educational purposes. Always respect a website's `robots.txt` and terms of service before scraping.

## 📄 License

MIT
