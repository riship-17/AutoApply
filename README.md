# 🚀 Job & Internship Discovery Automation Platform

> A production-grade automation system that finds relevant internships and entry-level jobs, filters them based on your criteria, and notifies you instantly via Telegram.

![Node.js](https://img.shields.io/badge/Node.js-green) ![MongoDB](https://img.shields.io/badge/MongoDB-green) ![Automation](https://img.shields.io/badge/Automation-blue)

## 📌 Problem Solved
Applying to internships is a numbers game. Manually checking 50+ career pages daily is inefficient and error-prone. This tool automates the discovery process, ensuring you never miss a "New Grad" or "Summer 2025" opening while you sleep.

## ✨ Features
- **Automated Scraping**: Periodically checks career pages and job boards.
- **Smart Filtering**: Filters for keywords like "Intern", "New Grad", removing "Senior" roles.
- **Deduplication**: Uses URL hashing to prevent duplicate alerts.
- **Instant Notifications**: Sends a Telegram message with a direct apply link.
- **Respectful**: Adheres to rate limits and `robots.txt` ethical standards.

## 🏗 System Architecture
1. **Scheduler**: `node-cron` triggers the pipeline every 4 hours.
2. **Scrapers**: Modular scrapers fetch jobs from configured sources (Greenhouse, Lever, etc.).
3. **Filter Engine**: Removes irrelevant roles (Senior/Staff) and matches desired location/skills.
4. **Database**: MongoDB stores job history and prevents duplicates.
5. **Notification Service**: Queues and sends alerts via Telegram Bot API.

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (Local or Atlas)
- Telegram Bot Token needed for notifications

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/job-discovery-platform.git
   cd job-discovery-platform
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment**
   Copy `.env.example` to `.env` and fill in your details:
   ```bash
   cp .env.example .env
   ```
   *Edit `.env` to add your `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID`.*

4. **Run Locally**
   ```bash
   npm start
   ```

### Usage
- The server starts on port 3000.
- The scraper runs automatically every 4 hours.
- To trigger a manual scan:
  ```bash
  curl -X POST http://localhost:3000/trigger-scan
  ```

## 📂 Project Structure
```
src/
 ├── config/            # Environment setup
 ├── jobs/              # Mongoose definitions
 ├── scrapers/          # Scraper implementations
 ├── services/          # Business logic (Filter, DB, Notifications)
 └── worker.js          # Pipeline orchestration
```

## 🛡 Legal & Ethical Disclaimer
This tool is for **personal use only**. It is designed to respect server load by using conservative rate limits. Do not use this tool to scrape data for commercial resale or in violation of any website's Terms of Service.

## 🔮 Future Roadmap
- [ ] Add Resume Parsing for AI matching score.
- [ ] Add React Dashboard for analytics.
- [ ] Expand scraper library (Lever, Ashby).

---
*Built with ❤️ by [Your Name]*
