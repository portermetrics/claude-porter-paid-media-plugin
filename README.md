# Paid Media by Porter Metrics

One place for every ad budget. Claude compares Google, Meta, TikTok, LinkedIn and Microsoft on the same terms, watches the pace of spend and proposes where the next dollar goes.

## What you can ask

- "Which channel gives me the cheapest conversion?"
- "Are we going to spend the whole budget this month?"
- "Where would you move 1,000 dollars?"
- "Audit all my ad accounts."
- "Create a paid media report for my client."
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `compare-channels` and `budget-pacing`.
- **Skills:** google ads reporting, google ads audit, google ads search terms, google ads campaign management, facebook ads reporting, facebook ads campaign builder, facebook ads campaign editing, facebook ads troubleshooting, facebook ads account audit, tiktok ads reporting, tiktok ads audit, tiktok ads campaign management, linkedin ads reporting, linkedin ads audit, linkedin ads campaign management, microsoft ads reporting, microsoft ads audit, microsoft ads campaign management and paid media comparison, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `ad-creative-test-plan`, `meta-ad-library-scraper`, `meta-ads-dashboard`, `meta-ads-utm-builder`, `meta-ads-video-script-writer`, `search-terms-audit`, `google-ads-ad-relevance-audit`, `google-ads-results-scraper`, `ad-landing-page-outline-builder`, `landing-page-hero-section-writer`, `paid-media-brief-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Ads API, Meta's official Marketing API, TikTok's official Marketing API, LinkedIn's official Marketing API and the official Microsoft Advertising API with the access you grant when you sign in. Pinterest, Snapchat, Reddit, X, Amazon, Apple and DV360 ads work through the same server. Through it, Claude can:

- **Read** in Google Ads, campaigns, ad groups, ads, keywords, search terms, audiences and performance; in Facebook Ads, campaigns, ads, audiences, lead forms and performance; in TikTok Ads, campaigns, ad groups, ads, audiences, comments and performance; in LinkedIn Ads, campaign groups, campaigns, creatives and performance; in Microsoft Ads, campaigns, ad groups, ads, keywords, search queries and performance.
- **Create** in Google Ads, campaigns, ad groups, ads, keywords, negative keywords, assets, audiences and budgets; in Facebook Ads, campaigns, ad sets, ads, audiences and lead forms, always paused; in TikTok Ads, campaigns, ad groups, ads, audiences, catalogs and lead tasks; in LinkedIn Ads, campaign groups, campaigns and creatives; in Microsoft Ads, campaigns, ad groups, ads and keywords.
- **Change** in Google Ads, budgets, bids, targeting, content and status, including turning campaigns on, which **spends money**; in Facebook Ads, budgets, targeting and status, including activating ads, which **spends money**; in TikTok Ads, budgets, targeting, content and status, including turning ads on, which **spends money**; in LinkedIn Ads, budgets, targeting and status, including turning campaigns on, which **spends money**; in Microsoft Ads, budgets, bids, content and status, including turning campaigns on, which **spends money**.
- **Delete** in Google Ads, campaigns, ad groups, ads, keywords, assets and budgets; in Facebook Ads, campaigns, ad sets, ads and audiences; in TikTok Ads, audiences; in LinkedIn Ads, campaign groups, campaigns and creatives; in Microsoft Ads, campaigns, ad groups, ads and keywords. Deleting cannot be undone.
- **Read and change** the other platforms of this server with the actions Porter has for them, such as creating, editing and deleting campaigns.
- **Send** to Meta the images, videos and customer lists you ask to upload.
- **Send** to TikTok the images, videos and customer files you ask to upload, and the comment replies you approve.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-paid-media --marketplace portermetrics/claude-porter-paid-media-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com
