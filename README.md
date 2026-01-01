# 📱 Mobile Plan Scraping & Comparison Platform

A full-stack web application to **scrape, compare, and search mobile data plans** from Canada's top telecom providers — Bell, Rogers, Freedom, Virgin, and Telus. Built with a Spring Boot backend and React + Vite frontend, this project demonstrates real-world use of data structures, algorithms, and web scraping.

---

## 🚀 Features

- **Web Scraping** — Automatically crawls and extracts mobile plan data from Bell, Rogers, Freedom, Virgin, and Telus websites using Jsoup.
- **Smart Search** — Keyword-based search powered by an **AVL Tree** for efficient plan lookup.
- **Spell Check** — Detects and corrects search query typos using **edit distance (Levenshtein)** algorithm.
- **Word Completion** — Auto-suggests search terms using a custom **Trie / Dictionary** structure.
- **Page Ranking** — Ranks plans by relevance using a custom **Page Ranking** algorithm.
- **Search Frequency Tracking** — Logs and tracks popular search terms over time.
- **Multi-Provider Support** — Compare plans side-by-side from 5 major Canadian carriers.
- **Responsive UI** — Clean React interface with loading states, error handling, and filtering.

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| Java 23 | Core language |
| Spring Boot 3.4.3 | REST API framework |
| Jsoup | HTML scraping / parsing |
| Maven | Dependency management |
| JSON (org.json) | Data serialization |

### Frontend
| Technology | Purpose |
|---|---|
| React 19 | UI framework |
| Vite 6 | Build tool & dev server |
| JavaScript (ES Modules) | Core language |
| CSS Modules | Component styling |

---

## 📂 Project Structure

```
mobile-plan-scraping/
├── backend/
│   ├── src/main/java/com/example/mobilePlanAPI/
│   │   ├── Controller.java              # REST API endpoints
│   │   ├── Crawling.java                # Web scraping logic (Jsoup)
│   │   ├── DataPlanAVLTree.java         # AVL Tree for plan indexing
│   │   ├── DataPlanKeywordExtract.java  # Keyword extraction from plans
│   │   ├── DataPlanPageRanking.java     # Page ranking integration
│   │   ├── Dictionary.java              # Trie-based word dictionary
│   │   ├── FrequencyCount.java          # Word frequency counter
│   │   ├── GetAllPlans.java             # CSV reader utility
│   │   ├── InputSpellCheck.java         # Spell check with edit distance
│   │   ├── MobilePlanApiApplication.java# Spring Boot entry point
│   │   ├── PageRanking.java             # Page rank algorithm
│   │   ├── SearchFrequency.java         # Search frequency logger
│   │   └── spellcheck.java             # Core spell check engine
│   ├── bell.csv / rogers.csv / ...      # Scraped plan data
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx                      # Root component with state management
│   │   └── Components/
│   │       ├── Navbar/                  # Navigation bar
│   │       ├── Search/SearchFilter.jsx  # Search input with filters
│   │       ├── Cards/Card.jsx           # Plan display card
│   │       ├── Spinner/                 # Loading spinner
│   │       ├── Loader/                  # Skeleton loader
│   │       ├── Error/ErrorAlert.jsx     # Error display component
│   │       └── Button/                  # Reusable button
│   ├── package.json
│   └── vite.config.js
└── README.md
```

---

## ⚙️ Setup & Installation

### Prerequisites
- Java 23+
- Maven 3.8+
- Node.js 18+ & npm

### Backend Setup

```bash
cd backend
./mvnw spring-boot:run
```

The backend API will start at `http://localhost:8080`.

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend dev server will start at `http://localhost:5173`.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/hello` | Health check |
| `GET` | `/get-plans` | Scrape and return all plans (live) |
| `GET` | `/get-all-plans?companyName={name}` | Get plans from CSV by provider |
| `GET` | `/spell-check?input={query}` | Spell-check a search query |
| `GET` | `/getsuggestion?text={prefix}` | Get word completion suggestions |
| `GET` | `/search?query={query}` | Search plans by keyword |
| `GET` | `/page-rank` | Get plans sorted by page rank |
| `GET` | `/search-frequency` | Get most searched terms |

**Supported company names:** `bell`, `rogers`, `freedom`, `virgin`, `telus`

---

## 🧠 Data Structures & Algorithms Used

| Feature | DSA Used |
|---|---|
| Plan Search | AVL Tree (balanced BST) |
| Spell Check | Edit Distance / Levenshtein Algorithm |
| Word Suggestions | Trie (Dictionary) |
| Page Ranking | Custom weighted scoring algorithm |
| Frequency Count | HashMap + sorting |

---

## 📸 Screenshots

> **Homepage — Plan Comparison View**
> Search and filter plans by provider with real-time results.

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is for educational purposes. Data is scraped for academic comparison only.

---

## 👨‍💻 Authors

- **Romit** — [@Romit1605](https://github.com/Romit1605)

