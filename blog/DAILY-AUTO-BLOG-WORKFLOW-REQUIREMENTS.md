# Free PDF Master Daily Auto-Blog Workflow Requirements

Status: requirements specification only. This file does not itself run automation.
Timezone: Asia/Karachi (Pakistan).
Target cadence: one successfully published English article per day, around 08:00 Pakistan time.

## Required daily sequence

1. Read the approved keyword bank and the persistent keyword-use history before researching or drafting.
2. Inspect the live blog index, sitemap, and existing article files. Build a list of already-used primary keywords, titles, URLs, topics, and search intents.
3. Research a fresh topic and keyword suitable for the United States English-language audience. Prefer relevant, attainable buyer/help intent and lower competition where reliable data is available. Check current search results and competing pages before selection.
4. Choose one unused primary keyword that matches a tool that is actually implemented on Free PDF Master. Never invent search volume, keyword difficulty, CPC, or competitor facts. Clearly mark unavailable metrics as unverified.
5. Enforce uniqueness: a primary keyword may be used only once. Record the exact keyword, normalized keyword, topic/search-intent cluster, title, slug, publication date, and research evidence in a persistent history file before or atomically with publication. Check aliases and close variants as well as exact matches. Do not reuse a keyword after a failed or partial run if it has already been reserved; resume that run or release the reservation safely.
6. Avoid duplicate or near-duplicate articles. A different phrase for the same search intent is not a new topic. If the topic overlaps an existing article or a previously used intent cluster, select another unused topic.
7. Write one original, useful, accurate article in English. It must answer the search intent, include practical steps, limitations, FAQs where useful, and links to the exact relevant PDF tool. Do not claim unsupported features. In particular, PDF-to-PNG exports PNG, image-to-PDF accepts JPG/PNG, PDF-to-text extracts selectable text only and is not OCR. Do not write guides for unimplemented PDF-to-Word, OCR, or other unavailable tools.
8. Create an accurate SEO title, meta description, canonical URL, readable unique slug, headings, internal links, and relevant structured data only when appropriate. Avoid keyword stuffing and misleading claims.
9. Generate a topic-matched original article image. Save it under blog/images with a descriptive filename, optimize/compress it to approximately 0.25–0.30 MB where visual quality permits, and include meaningful alt text. Verify that the file exists, is a valid image, and loads from the article before publishing. Never publish a broken or missing image.
10. Add the article to blog/index.html and sitemap.xml, and update the persistent keyword history. Ensure internal links and canonical URL are correct.
11. Run validation: HTML structure, required metadata, unique title/slug/primary keyword, working local links, image existence, sitemap entry, and no unsupported product claims.
12. Publish only after every required validation passes. Commit the article, image, index, sitemap, and history together so the site cannot show a partial article. The existing Cloudflare deployment workflow can then deploy the commit.
13. Record the run result, selected keyword, title, URL, image path, commit SHA, and any failure reason in a daily log.

## Failure and safety rules

- Publish at most one article per scheduled day.
- If no unused, relevant keyword passes the uniqueness and quality checks, do not repeat a keyword. Log that no suitable keyword remains and stop.
- If keyword research, content generation, image generation, image validation, or deployment fails, do not publish a half-finished article. Log the failure and retry safely without creating a duplicate.
- Do not fabricate research metrics, citations, search-result findings, image files, or successful deployment status.
- Do not generate articles targeting features the site does not currently support.
- Keep the approved keyword bank as a source, not as permission to use every phrase as a separate article. Supporting phrases in the same intent cluster must not become duplicate standalone posts.

## Required persistent files

- Approved keyword bank: blog/approved-keyword-bank-free-tools-2026-12-03.md
- Keyword/article history: create and maintain a dedicated machine-readable history file (for example, blog/keyword-usage-history.json).
- Daily run log: create and maintain a dedicated log (for example, blog/auto-blog-log.md).

## Credentials and implementation prerequisites

The repository currently contains a Cloudflare deployment workflow only. A separate scheduled content-generation workflow and its scripts are required to perform the steps above. A working implementation needs authorized credentials for a language-model/content API, a keyword/search research source, and an image-generation service, stored as GitHub Actions secrets. Never put API keys in source files or logs. Until those scripts, secrets, and scheduled workflow are configured and tested, daily article generation and image creation are NOT active.
