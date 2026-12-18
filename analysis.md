# Project Analysis

## 1. Automated Components
Using a company name and one (or more) seed domains, the system automatically discovers:

| Signal | Method |
|---|---|
| Additional owned domains | Tavily search -> LLM inference -> RDAP ownership validation |
| Brand visual assets | HTML scraping |
| Industry keywords | Tavily search -> LLM mapped to GICS taxonomy |
| Key executives | Tavily search -> LLM structured extraction |
| Social media profiles | Tavily search -> LLM URL extraction |

## 2. Trade-offs
- **LLM for inference only:** The LLM is only used to infer domain names and extract structured data from search snippets. Ownership is always confirmed deterministically.
- **Google Search fallback for people:** When Tavily search snippets don't contain a source URL for an executive, the prompt instructs the LLM to use a Google Search URL as the `source_url` fallback. This keeps the `Person` schema valid without hallucinating fake URLs.
- **External rate limits:** Beyond Tavily and OpenAI, RDAP registry servers have undocumented limits that can trigger throttling, resulting in `is_confirmed_owned: false`. Also, few social media platforms block programmatic HEAD requests, thus dropping their social links from output.
- **RDAP coverage is partial:** Many ccTLD registrars do not participate in the IANA RDAP bootstrap. Domains where RDAP returns no record are correctly left as `is_confirmed_owned: false` (to avoid guessing).
