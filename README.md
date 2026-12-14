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

## What can the Distribb server change?

Connecting the Distribb Plugin gives Claude access to more tools than the five SEO skills use. Which actions are available depends on your permissions and the accounts you connect to Distribb.

| Where | What the server can do |
| --- | --- |
| Your website | `create_article` and `update_article` can save, edit and schedule articles. A scheduled article can go live without another prompt. `publish_article` can publish it now. `review_optimization` can approve or reject an edit, and `publish_optimization` can replace content on a live page. |
| Images and video | `upload_image`, `upload_social_media` and `screenshot_page` can copy files or capture a web page and host the result at a public URL. Anyone with the link can view it. |
| Social accounts | `publish_social_post` can publish or schedule captions, images and videos. You can set up automatic replies when you publish or use `configure_social_post_auto_reply` later. The rule can send people a direct message when they comment. You can also change or disable the rule. |
| Google Business Profile | `gbp_reply_review` can post a public reply to a customer review in your business's name. |
| Projects and credits | `create_project`, `start_onboarding` and `update_project` can add a site, start writing articles, change publishing times and switch backlink participation on or off. Research and article generation can use plan credits. `set_article_plan` changes the monthly article count within your subscription. |
| Account access | `connect_website`, `connect_search_console` and `connect_integration` can link a publishing destination, select a Search Console property or open a sign-in page. When you authorize an account, you grant Distribb the access shown on the consent screen. |

The server also offers `run_integration_action`. Depending on the connected service, you can use it for the following tasks.

- Send emails, direct messages and replies, queue outreach and set up recurring triggers.
- Publish, edit or delete social posts, delete your replies to Google reviews and publish website pages.
- Create drafts, run scans, switch integrations on or off and retry a failed publication.
- Create, launch, pause or change paid campaigns and ad budgets. Starting an ad or raising its budget can spend money on your connected ad account.

Check the account, audience, content and timing before you approve a send, publication or deletion. Review any change to access and the amount you could pay before approving it. For a read-only review, ask Claude to show its findings in the chat and leave your accounts unchanged.

## If a report is empty

Check that you selected the right website and that its data source is connected. If the project is missing, reconnect with the Distribb account that owns it. For access or security questions, contact [support@distribb.io](mailto:support@distribb.io).

[Help Center](https://distribb.io/help) · [API documentation](https://distribb.io/api-docs) · [Terms](https://distribb.io/terms) · [MIT license](LICENSE)
