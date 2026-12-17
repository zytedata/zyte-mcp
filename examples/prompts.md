# Example prompts for Zyte MCP

Name Zyte in the prompt so your agent uses Zyte MCP rather than its own browsing. The tool in brackets is the one your agent usually calls.

## Read a page
- `Fetch https://books.toscrape.com with Zyte and tell me the page title.` (`fetch_http`)
- `Fetch this page with Zyte as Markdown and summarise it in five bullets.` (`fetch_http`)
- `Open https://quotes.toscrape.com/js/ in a browser with Zyte and list the first five quotes.` (`fetch_page`)
- `Open this page in a browser with Zyte, accept the cookie banner and take a screenshot.` (`fetch_page_interactive`)

## Extract data
- `Extract the name, price, currency, availability and SKU from this product URL. Return JSON and flag any field that is missing from the page.` (`extract_from_http`)
- `List every book on https://books.toscrape.com/catalogue/page-1.html with title, price and rating.` (`extract_from_http`)
- `From this job posting, extract the title, company, location, salary range and posting date.` (`extract_from_http`)

## Search and research
- `Search the web with Zyte for "zyte api pricing" as seen from Germany.` (`search`)
- `Search for the latest official sources about [topic]. Fetch the five best pages, including any ordinary browsing cannot read, and cite a URL for every claim.` (`search`, `fetch_http`)

## Plan and cost
- `Does Zyte API support example.com, and how much does a request to it cost?` (`zyte_api_domain_pricing`)
- `Where did most of my spend go in the last billing period? Break it down by domain and highlight any anomalies.` (`zyte_api_usage_stats`)

## Scrapy Cloud
- `List my Scrapy Cloud projects and the last job of each spider.` (`scrapy_cloud_list_projects`, `scrapy_cloud_list_jobs`)
- `Why did the last job of my books spider fail?` (`scrapy_cloud_get_job`, `scrapy_cloud_get_job_log`)
- `Find the latest incomplete run for this spider. Compare it with the previous successful job, inspect the errors and show three affected item samples.`
- `Start this deployed spider with these arguments. If the item sample is correct, schedule it for 06:00 every weekday.` (`scrapy_cloud_run_spider`, `scrapy_cloud_create_periodic_job`)

## Zyte Agent
- `Use Zyte Agent to build a spider for the books on https://books.toscrape.com.` (`project_exploration_start`)
- `Set up monitoring and self-healing for my books spider. Ask me to review fixes before they are deployed.` (`monitoring_setup_start`, `monitoring_heal_policy`)
- More: [zytedata/zyte-agent prompts](https://github.com/zytedata/zyte-agent/blob/main/examples/prompts.md)
