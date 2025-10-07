# go-crawler
Web crawler project in goLang.

🕷️ Go Web Crawler Exercise (gocrawl)
This exercise challenges you to build a concurrent and robust web crawler in Go (Golang). The primary goal is to practice Go's concurrency primitives (goroutines and channels) while designing a system that efficiently and safely manages resource consumption (network requests) and state (visited URLs).

🚀 Getting Started
Prerequisites
Go (version 1.18 or higher) installed on your system.

Basic familiarity with Go's standard library packages, especially net/http and sync.

Setup
Clone this repository:

git clone [Your Repository URL]
cd gocrawl

Run the application with a starting URL:

go run main.go [STARTING_URL]
# Example: go run main.go [https://golang.org/](https://golang.org/)

🎯 Exercise Goals
Your implementation should achieve the following objectives:

Concurrency: Use goroutines and channels to fetch multiple URLs simultaneously.

Depth Control: Implement a mechanism to limit the crawling to a specified maximum depth (e.g., 3 levels deep).

URL De-duplication: Ensure no URL is visited more than once. This requires a concurrent-safe data structure to track visited links.

Error Handling: Gracefully handle network errors (e.g., 404s, timeouts) and non-HTML content without crashing.

Clean Output: Print the links found and the depth at which they were discovered.

💻 Implementation Notes
The following concepts are crucial for a successful Go crawler:

1. Concurrency Management
sync.WaitGroup: Use a sync.WaitGroup to monitor active worker goroutines. This is essential to prevent the main function from exiting before all background crawling tasks are complete.

Channels:

Use an unbuffered or buffered channel to manage the queue of URLs to be crawled.

Consider using a separate channel to handle errors or results back to the main thread.

2. State Management (De-duplication)
map[string]bool: A Go map is ideal for tracking visited URLs (map[URL] = true).

Concurrency-Safe Map: Since multiple goroutines will read from and write to the visited map simultaneously, you must protect it using one of the following methods:

A sync.RWMutex (Read/Write Mutex) to lock the map before access.

The sync.Map type (available since Go 1.9) for high-contention scenarios.

3. Parsing and Link Extraction
Use Go's built-in golang.org/x/net/html package for robust HTML parsing and traversing the DOM to find <a> tags and extract the href attribute.

The url package (net/url) is necessary for resolving relative paths into absolute URLs before adding them to the crawl queue.

📝 Example Output
A successful crawl should produce structured output similar to this:

[D=0] Crawling: [https://golang.org/](https://golang.org/)
[D=1] Found: [https://golang.org/doc/](https://golang.org/doc/)
[D=1] Found: [https://pkg.go.dev/](https://pkg.go.dev/)
[D=2] Crawling: [https://golang.org/doc/](https://golang.org/doc/)
[D=2] Found: [https://golang.org/doc/code.html](https://golang.org/doc/code.html)
...
Crawl finished. Visited 54 unique URLs.

🧪 Advanced Challenges (Optional)
Once the core crawler is functional, consider these advanced extensions:

Rate Limiting: Implement a token bucket or similar mechanism using channels and time.Ticker to limit the request rate, preventing accidental denial-of-service against the target host.

Robots.txt Adherence: Before crawling any domain, fetch and parse the /robots.txt file to ensure the crawler respects the site's rules.

Result Storage: Instead of just printing the output, integrate a local database (e.g., SQLite via database/sql) to store the fetched URLs and link relationships.