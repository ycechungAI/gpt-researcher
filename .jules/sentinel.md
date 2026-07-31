## 2025-05-24 - [Insecure Deserialization in Browser Cookies]
**Vulnerability:** Found `pickle` being used to save and load Selenium browser cookies in `gpt_researcher/scraper/browser/browser.py`. This poses an insecure deserialization vulnerability since an attacker could tamper with the cookie file and execute arbitrary code.
**Learning:** Even internal cache files or state files should not be handled with `pickle` as they could be modified maliciously.
**Prevention:** Use safer serialization formats such as `json` when dealing with data like cookies or session information.
