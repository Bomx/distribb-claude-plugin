# Distribb Plugin for SEO Planning

Which page should you update before you write another article? Ask Claude to check the queries bringing people to your site, compare them with the articles in Distribb, and draft a change for the page with the strongest opportunity.

## Connect your site

Add the Distribb Plugin, open its connection settings and sign in to [Distribb](https://distribb.io). Choose a project by its website. Connect Google Search Console in Distribb for search data and your CMS for publishing. Keyword research and AI visibility depend on your project's data and plan.

In Claude Code you can install directly from GitHub.

```text
/plugin install distribb-seo-planning --marketplace Bomx/distribb-claude-plugin
```

## Try these requests

- “Find five queries with plenty of impressions but few clicks over the last 28 days. Which page should I update first?”
- “Research ‘invoicing for freelancers’ in my market. Separate new article ideas from topics we already cover.”
- “Read the brief for my next planned article and draft the introduction here. Leave my calendar alone.”
- “Which pages received verified backlinks through Distribb? Show me the referring URLs.”
- “Which tracked buyer questions mention my competitors but leave my brand out? Show the evidence you have.”

## What the five skills do

**Search Console review** calculates click-through rates and suggests a specific edit. **Keyword planning** groups related searches by intent and checks your article calendar for overlap. **Article drafting** uses the saved brief and shows a draft before you decide whether to save or publish it. **Backlink review** separates incoming and outgoing links. **AI visibility** checks citations across the prompts your project tracks.

## Data and permissions

The skills use only the Distribb service at `https://distribb.io/mcp`. They send the project or article identifiers, filters, keywords and content needed for your request. Depending on the task, Claude can read project details, author names, article text, search performance, backlinks and AI visibility reports. Approved article changes can be stored in Distribb or published to your connected CMS. Scheduled articles can go live automatically on their publication date.

The bundle contains Markdown instructions and a remote server configuration. It runs no local scripts and keeps no separate copy of your data. Distribb retains service records as described in its [privacy policy](https://distribb.io/privacy).

## If a report is empty

Check that you selected the right website and that its data source is connected. If the project is missing, reconnect with the Distribb account that owns it. For access or security questions, contact [support@distribb.io](mailto:support@distribb.io).

[Help Center](https://distribb.io/help) · [API documentation](https://distribb.io/api-docs) · [Terms](https://distribb.io/terms) · [MIT license](LICENSE)
