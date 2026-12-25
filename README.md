# Awesome AI Visibility [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources on Generative Engine Optimization (GEO): how brands get named and cited by ChatGPT, Gemini, Claude, Perplexity, Google AI Overviews and AI Mode, and Microsoft Copilot.

AI visibility is the degree to which a brand, product or website is mentioned, recommended or cited when people ask questions to AI assistants and AI-powered search engines. Instead of 10 blue links, the user increasingly gets one synthesized answer with a handful of named brands and source links.

Generative Engine Optimization (GEO), sometimes called Answer Engine Optimization (AEO) or AI search optimization, is the practice of improving the odds that those answers include you. The term was popularized by the 2023 research paper "GEO: Generative Engine Optimization" by Aggarwal et al., which tested content changes against generative search engines.

GEO overlaps with classic SEO but is not identical. Crawlability, helpful content, clear structure and authority still matter. What changes is the unit of success (a mention or citation inside an answer rather than a ranked position), the retrieval pipeline (models blend their training data with live retrieval, and may fetch different sources than a traditional index ranks highly), and the measurement problem (answers vary by prompt, model, location and time, so tracking relies on sampling many prompts).

This list collects foundational explainers, research, official platform documentation, tracking tools, technical references and measurement guides. Entries are listed alphabetically within each section. Vendor entries are described neutrally and no ranking is implied. Disclosure: this list is maintained by [Essentras](https://essentras.com), which makes 2 of the tools listed; they follow the same rules as every other entry.

## Contents

- [Foundations and explainers](#foundations-and-explainers)
- [Research papers](#research-papers)
- [Official platform documentation](#official-platform-documentation)
- [AI visibility tracking tools](#ai-visibility-tracking-tools)
- [Free checkers](#free-checkers)
- [Technical](#technical)
- [Digital PR and earned media](#digital-pr-and-earned-media)
- [Measurement and analytics](#measurement-and-analytics)
- [Guides and articles](#guides-and-articles)
- [Communities and newsletters](#communities-and-newsletters)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [License](#license)

## Foundations and explainers

- [Ahrefs: Generative Engine Optimization](https://ahrefs.com/blog/geo-generative-engine-optimization/) - Overview of GEO growth strategies and the metrics used to evaluate them.
- [Backlinko: Generative Engine Optimization (GEO)](https://backlinko.com/generative-engine-optimization-geo) - Practical walkthrough of how to approach visibility in AI search.
- [Google Search Central: Top ways to ensure your content performs well in Google's AI experiences](https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search) - Google's own guidance for site owners on AI Overviews and AI Mode.
- [Semrush: Generative Engine Optimization (GEO)](https://www.semrush.com/blog/generative-engine-optimization/) - A practical guide to GEO concepts and tactics.
- [Wikipedia: Generative engine optimization](https://en.wikipedia.org/wiki/Generative_engine_optimization) - Encyclopedia entry covering the definition, history and terminology of GEO.

## Research papers

- [Enabling Large Language Models to Generate Text with Citations](https://arxiv.org/abs/2305.14627) - Gao et al. introduce ALCE, a benchmark for evaluating LLM answers that cite their sources.
- [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848) - Liu et al. audit commercial generative search engines and measure how often statements are supported by the citations given.
- [GEO: Generative Engine Optimization](https://arxiv.org/abs/2311.09735) - Aggarwal et al. define GEO and test content optimization methods on a benchmark of generative engine queries.
- [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Liu et al. show that model performance depends on where relevant information sits in a long context.
- [Manipulating Large Language Models to Increase Product Visibility](https://arxiv.org/abs/2404.07981) - Kumar and Lakkaraju study how text sequences can influence which products an LLM-based search recommends.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) - Lewis et al. introduce RAG, the pattern behind most AI search products that ground answers in retrieved documents.
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) - Gao et al. survey the RAG paradigms, retrieval methods and evaluation approaches.
- [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511) - Asai et al. train a model to decide when to retrieve and to critique its own outputs.
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) - Nakano et al. fine-tune a model to browse the web and answer questions with references.

## Official platform documentation

- [Anthropic: Does Anthropic crawl data from the web?](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) - Describes Anthropic's crawlers and how site owners can control access.
- [Applebot](https://support.apple.com/en-us/119829) - Apple's documentation of its web crawler and how to manage it.
- [Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmasters-guidelines-30fba23a) - Microsoft's guidance for getting content discovered and indexed in Bing.
- [Bing Webmaster Blog](https://blogs.bing.com/webmaster/) - Announcements and guidance from the Bing webmaster team.
- [Claude web search](https://www.anthropic.com/news/web-search) - Announcement of web search in Claude, which uses live sources with citations.
- [CCBot](https://commoncrawl.org/ccbot) - Common Crawl's crawler documentation; Common Crawl data is widely used in model training.
- [Google Search Central: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features) - How AI Overviews and AI Mode work with your content and what site owners can control.
- [Google Search Central: Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content) - Google's content quality guidance, referenced for AI features too.
- [Google Search Central: Overview of Google crawlers](https://developers.google.com/search/docs/crawling-indexing/overview-google-crawlers) - Lists Google's crawlers and user agents, including Google-Extended.
- [Google: Expanding AI Overviews and introducing AI Mode](https://blog.google/products/search/ai-mode-search/) - Google's announcement describing AI Mode in Search.
- [IndexNow](https://www.indexnow.org/) - Protocol for notifying participating search engines of new and updated URLs.
- [llms.txt](https://llmstxt.org/) - Proposal for a /llms.txt file that gives language models a concise, curated view of a site.
- [Microsoft Copilot](https://www.microsoft.com/en-us/microsoft-copilot) - Product page for Microsoft's AI assistant.
- [OpenAI: Introducing ChatGPT search](https://openai.com/index/introducing-chatgpt-search/) - OpenAI's announcement of web search in ChatGPT with linked sources.
- [OpenAI: Overview of OpenAI crawlers](https://platform.openai.com/docs/bots) - Documents GPTBot, OAI-SearchBot and ChatGPT-User and how robots.txt applies to each.
- [Perplexity Crawlers](https://docs.perplexity.ai/guides/bots) - Documents PerplexityBot and Perplexity-User and how to manage them.
- [Perplexity Publishers' Program](https://www.perplexity.ai/hub/blog/introducing-the-perplexity-publishers-program) - Announcement of Perplexity's program for publishers.
- [schema.org](https://schema.org/) - The shared vocabulary for structured data used by major search engines.

## AI visibility tracking tools

Tools that monitor how brands appear in AI answers. Listed alphabetically, with no endorsement implied.

- [Ahrefs Brand Radar](https://ahrefs.com/brand-radar) - Ahrefs feature for studying a brand's mentions and visibility in AI answers.
- [Am I the Answer](https://amitheanswer.com/) - AI visibility audit that checks whether ChatGPT, Perplexity, Google AI Overviews and Claude name a local business for the questions its customers ask, and shows which competitors are recommended instead.
- [AthenaHQ](https://athenahq.ai/) - Platform for tracking and optimizing brand presence in AI search.
- [Bluefish](https://bluefishai.com/) - Enterprise platform focused on how brands appear across AI assistants.
- [BrightEdge](https://www.brightedge.com/) - Enterprise SEO platform that also covers AI search visibility.
- [Conductor](https://www.conductor.com/) - Enterprise SEO and content platform with AI search features.
- [Essentras AI Tracker](https://essentras.com/ai-tracker) - Tracks what several AI assistants say about a brand or domain.
- [Evertune](https://www.evertune.ai/) - Platform that measures brand representation across AI models.
- [Goodie](https://www.higoodie.com/) - Answer engine optimization and AI search platform.
- [Gumshoe](https://gumshoe.ai/) - AEO and GEO platform for monitoring brand presence in AI answers.
- [Peec AI](https://peec.ai/) - AI search analytics platform aimed at marketing teams.
- [Profound](https://www.tryprofound.com/) - Marketing platform for tracking and improving visibility in AI answer engines.
- [Rankscale](https://rankscale.ai/) - AI visibility platform covering assistants such as ChatGPT and Perplexity and Google AI Overviews.
- [Scrunch](https://scrunch.com/) - Platform for AI search visibility monitoring and optimization.
- [Search Atlas](https://searchatlas.com/) - SEO automation platform that includes AI visibility features.
- [Semrush AI Visibility](https://www.semrush.com/ai-seo/) - Semrush's AI search visibility toolkit.
- [seoClarity](https://www.seoclarity.net/) - Enterprise SEO platform with AI search tracking.
- [Similarweb](https://www.similarweb.com/) - Digital intelligence platform; see its site for current AI search and AI traffic features.
- [SISTRIX](https://www.sistrix.com/) - SEO toolbox from SISTRIX; see its site for current AI search features.
- [Writesonic](https://writesonic.com/) - Content platform that offers an AI search visibility product.
- [XFunnel](https://www.xfunnel.ai/) - Platform for measuring and improving performance across AI platforms.

## Free checkers

- [Essentras AI Visibility Score](https://essentras.com/tools/ai-visibility-score) - Free check of whether AI assistants are likely to cite a given site.
- [HubSpot AI Search Grader](https://www.hubspot.com/aeo-grader) - Free brand check for how a business shows up in AI search.
- [Rich Results Test](https://search.google.com/test/rich-results) - Google's tool for testing whether a page's structured data can be parsed.
- [Schema Markup Validator](https://validator.schema.org/) - Validates schema.org structured data on a page or snippet.

## Technical

- [Create and submit a robots.txt file](https://developers.google.com/search/docs/crawling-indexing/robots/create-robots-txt) - Google's guide to writing robots.txt rules.
- [Content Signals](https://contentsignals.org/) - Cloudflare-backed vocabulary for expressing how content may be used by AI in robots.txt.
- [Cloudflare AI Crawl Control](https://developers.cloudflare.com/ai-crawl-control/) - Documentation for monitoring and controlling AI crawler access at the CDN level.
- [Cloudflare: Content Signals Policy](https://blog.cloudflare.com/content-signals-policy/) - Explains the content signals added to robots.txt for AI use preferences.
- [Getting started with schema.org](https://schema.org/docs/gs.html) - Introductory guide to marking up pages with schema.org types.
- [General structured data guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) - Google's quality and policy rules for structured data.
- [Intro to how structured data markup works](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) - Google's introduction to structured data formats and testing.
- [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) - W3C specification for the JSON-based linked data format commonly used for schema.org markup.
- [Rendering on the web](https://web.dev/articles/rendering-on-the-web) - Explains server-side, client-side and static rendering trade-offs relevant to crawlers that do not run JavaScript.
- [Robots meta tags specifications](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) - Page-level directives such as nosnippet that affect how content is shown.
- [Robots.txt introduction and guide](https://developers.google.com/search/docs/crawling-indexing/robots/intro) - Explains what robots.txt does and does not control.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) - The IETF standard for robots.txt.
- [Sitemaps.org](https://www.sitemaps.org/) - The sitemap protocol specification.
- [The Web Robots Pages](https://www.robotstxt.org/) - Reference material on robots.txt and web crawlers.

## Digital PR and earned media

- [Ahrefs: Digital PR beginner's guide](https://ahrefs.com/blog/digital-pr/) - Introduction to earning coverage and links from third-party publications.
- [Featured](https://featured.com/) - Marketplace connecting experts with publishers seeking quotes.
- [Qwoted](https://www.qwoted.com/) - Platform connecting journalists with expert sources.
- [SourceBottle](https://www.sourcebottle.com/) - Service connecting journalists and bloggers with expert sources.
- [Wikidata: Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction) - Overview of the open knowledge base that feeds many entity and knowledge graph systems.
- [Wikipedia: Notability](https://en.wikipedia.org/wiki/Wikipedia:Notability) - Wikipedia's criteria for what topics merit an article, relevant before attempting any entity page.

## Measurement and analytics

- [Cloudflare Radar](https://radar.cloudflare.com/ai-insights) - Public data on AI crawler and bot traffic across the web.
- [Google Analytics: Campaigns and traffic sources](https://support.google.com/analytics/answer/11242841) - How GA4 attributes sessions, useful for grouping AI assistant referrals.
- [Google Search Console](https://search.google.com/search-console/about) - Free tool for monitoring search performance, including AI features traffic.
- [Search Console Help: About Search Console](https://support.google.com/webmasters/answer/9128668) - Official documentation for Search Console reports.

## Guides and articles

- [Ahrefs Blog](https://ahrefs.com/blog/) - SEO and marketing research, including studies on AI search.
- [Google Search Central Blog](https://developers.google.com/search/blog) - Official announcements and guidance from Google's Search team.
- [Moz Blog](https://moz.com/blog) - SEO and marketing articles from Moz.
- [Moz SEO Learning Center](https://moz.com/learn/seo) - Foundational SEO reference material that still underpins GEO.
- [Search Engine Journal](https://www.searchenginejournal.com/) - News and how-to coverage of search, including AI search.
- [Search Engine Land](https://searchengineland.com/) - Daily news and analysis on search marketing and AI search.
- [Search Engine Roundtable](https://www.seroundtable.com/) - Daily news on search engine changes and community discussion.
- [SparkToro Blog](https://sparktoro.com/blog/) - Audience research and studies on search and discovery behavior.

## Communities and newsletters

- [Growth Memo](https://www.growth-memo.com/) - Kevin Indig's newsletter on SEO and growth, including AI search analysis.
- [Lily Ray](https://lilyraynyc.substack.com/) - Newsletter on SEO, search quality and AI search.
- [Marie Haynes Newsletter](https://www.mariehaynes.com/newsletter/) - Newsletter on search and AI news.
- [r/SEO](https://www.reddit.com/r/SEO/) - Large community forum for SEO discussion.
- [Search Off the Record](https://search-off-the-record.libsyn.com/) - Podcast from the Google Search Relations team.
- [SEOFOMO](https://seofomo.co/) - Weekly newsletter on SEO and AI search news.

## Related lists

- [Awesome](https://github.com/sindresorhus/awesome) - The main index of awesome lists.
- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) - Curated list of large language model resources.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - Collection of Model Context Protocol servers.
- [Awesome RAG](https://github.com/Danielskry/Awesome-RAG) - Curated list of retrieval-augmented generation resources.
- [essentras-claude-plugin](https://github.com/essentras-git/essentras-claude-plugin) - Claude plugin for SEO and AI visibility workflows.
- [essentras-mcp](https://github.com/essentras-git/essentras-mcp) - MCP connector docs and clients for SEO and AI visibility.
- [pr-playbook](https://github.com/essentras-git/pr-playbook) - Open press release and digital PR playbook.
- [search-engine-optimization](https://github.com/marcobiedermann/search-engine-optimization) - Checklist and collection of SEO resources.
- [seo-tools-cli](https://github.com/essentras-git/seo-tools-cli) - Small CLI for domain authority, AI visibility and cited sources.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) first.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

To the extent possible under law, Essentras has waived all copyright and related or neighboring rights to this work.
