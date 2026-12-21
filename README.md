# AdCopilot for X Ads (Twitter Ads)

X Ads (Twitter Ads) help in your AI client, through AdCopilot. This plugin gives
Claude the steps to read and review the X ad accounts you connect, to make changes
there, each proposed first, to check your X Pixel in Google Tag Manager, to read X
traffic and conversions in Google Analytics (GA4), and to plan and write for X Ads. It
works through two connectors: the AdCopilot connector (`adcopilot`), which reaches your Google products,
and the X Ads by AdCopilot connector (`x`), made and run by Atromx Intelligence, not by X Corp, which reads and changes your X ad accounts.

Made by Atromx Intelligence (https://adcopilot.cloud). Not affiliated with or endorsed by X Corp. X and Twitter are trademarks of X Corp. Not related to other products named AdCopilot.

## What it does today

- **Reads your X ad accounts** (`x_get_context`, `x_ad_accounts`,
  `x_account_overview`, `x_campaigns`, `x_ad_groups`, `x_promoted_posts`,
  `x_funding_sources`): campaigns, ad groups, promoted posts, funding sources and
  their results for the last 30 days, under X's own metric names for each objective.
- **Reviews them** (`x_account_audit`, `x_budget_pacing`, `x_period_compare`,
  `x_wasted_spend`, `x_bidding_audit`): an audit, budget pacing, a period against the
  one before, spend with no results, and bids against the real cost. These are
  AdCopilot's own checks and arithmetic on X's figures, and they read nothing more
  from X.
- **Makes changes** in your X ad accounts, each proposed first with its before and after: pause or resume a campaign, ad group or promoted post (`x_set_status`), a campaign's daily or total budget (`x_update_budget`), an ad group's bid (`x_update_bid`), new campaigns (`x_create_campaign`) and new ad groups copied from one you have (`x_create_ad_group`), created paused, for you to switch on in X Ads, and promoting a post that already exists (`x_promote_post`) in a paused ad group. It deletes nothing on X and writes no post text. Changes need write access on your X login, which you give only if you choose; the reads work without it.
- **Keeps X on its own.** X figures are never added to figures from any other source.
  Beside X traffic from Analytics it shows X's own figure of the same kind and names each source.
- **Checks your X Pixel in Google Tag Manager** (`gtm_list_accounts`,
  `gtm_list_containers`, `gtm_list_workspaces`, `gtm_list_tags`,
  `gtm_list_triggers`, `gtm_list_version_headers`). It finds X's base code and event
  code in your tags, says which pixel id and trigger they use and whether they sit in
  a draft, and names the proof that the pixel fires. When you paste the code from your
  own Events Manager, it proposes a Custom HTML tag and a thank-you-page trigger first,
  then stages them (`gtm_create_trigger` and `gtm_create_tag`, with
  `gtm_list_built_in_variables` and `gtm_enable_built_in_variable` for the Page Path
  variable). Staged means in a workspace named AdCopilot, never published.
- **Reads X traffic and key events in Google Analytics (GA4)**
  (`ga4_list_account_summaries`, `ga4_get_metadata`, `ga4_run_report`,
  `ga4_list_conversion_events`) by source, medium and campaign, and finds UTM
  mistakes: t.co rows with no campaign, one campaign spelled several ways, and a
  medium that Analytics does not group as paid.
- **Guides conversion setup** in X's Events Manager, from X's own help pages, checked
  23 October 2026.
- **Plans campaigns and drafts promoted-post copy.** This is Claude's own work and reads
  no X ad account: it checks your X connection (`x_get_context`) and reads your saved business profile (`get_org_context`) when the `adcopilot` sign-in is done.
- **Does the budget pacing math** from the figures you give it. Claude's own work,
  with no tool. With X connected, the review reads the spend from X itself.

## What it does not read or show

Every skill and command opens with this, once:

> Today this plugin reads and reviews the X ad accounts you connect (campaigns, ad groups, promoted posts, funding sources and their results for the last 30 days) and makes changes there (pause or resume, a campaign's budget, an ad group's bid, new campaigns and ad groups, created paused, for you to switch on in X Ads, and promoting a post that already exists), checks your X Pixel and tags in Google Tag Manager, reads X traffic and key events in Google Analytics (GA4), checks UTM tags, guides conversion setup, plans campaigns, drafts post copy and does the budget pacing math. AdCopilot proposes each change first.

From X it never reads post text or media, audiences or other people's data.
It never shows or keeps demographics, locations or targeting: to copy an ad group, it sends that ad group's own targeting back to X as X stores it, without showing or keeping it.
It never shows or keeps a funding source's description. X results cover the last 30 days. Spend for the last 3
days is X's estimate and can change for up to 14 days.

## The connectors

The plugin is MIT licensed. The two connectors it brings, `adcopilot` and `x`, are
hosted services, so you need an AdCopilot account to use them.

X Ads is not part of Free. The X connector's own answer says what your workspace's
plan includes.

## Install

**Claude on the web, Cowork and the desktop app.** Open Customize, then Plugins,
search for AdCopilot for X Ads, and Add it. Then open the plugin's Connectors tab,
Connect `x` (X Ads by AdCopilot, made and run by Atromx Intelligence, not by X Corp) first and sign in. Connect `adcopilot` only if you also use Google Tag Manager or Google Analytics.

**Claude Code.** Run `/plugin marketplace add AtromxIntelligence/adcopilot-x-ads-plugin`,
then `/plugin install adcopilot-x-ads@adcopilot-x-ads-plugin`, then `/mcp` to sign in
to `x` first, which Claude Code shows as `plugin:adcopilot-x-ads:x`. Sign in to `adcopilot` only if you also use Google Tag Manager or Google Analytics.

The first time you sign in to `x`, AdCopilot's page asks you to let your AI client use
X Ads by AdCopilot. Press **Approve**.

**Then, once,** connect your X login on the AdCopilot dashboard, under Platforms: the
`setup` command gives you the link. Which X ad accounts the plugin can read depends on
your role on each one at X, and AdCopilot reads only the ones switched on there. Only
if you also use Google Tag Manager or Google Analytics, connect them in AdCopilot at
https://app.adcopilot.cloud. Which containers and properties the plugin can see
depends on the Google login you connect.

## Already use another AdCopilot plugin?

The `adcopilot` connector is one connector and one AdCopilot account, whichever
AdCopilot plugins you add. Every AdCopilot plugin points at the same address for it,
so your AI client treats them as one connector. In Claude Code, `/mcp` shows it once,
under whichever AdCopilot plugin loaded first, and the sign-in belongs to that entry.
If Claude asks you to sign in again after you add or remove an AdCopilot plugin, run
`/mcp` and sign in once. The `x` connector belongs to this plugin and has its own
sign-in.

## What you get

Four commands. `setup` checks both sign-ins and says what is connected, `review`
follows the `x-review` skill, `check` follows the `x-ads-tracking` skill, and `plan`
follows the `x-ads-plan` skill. In Claude Code they are named
`/adcopilot-x-ads:setup`, `/adcopilot-x-ads:review`, `/adcopilot-x-ads:check` and
`/adcopilot-x-ads:plan`.

Seven skills. `x-connect` connects your X login and passes on the link, the plan line and any reconnect
reason exactly as the X connector sends them. `x-review` reviews your X ad accounts, and `x-changes` makes
changes there, one at a time, each proposed first. `x-ads-tracking`, `x-ads-traffic`, `x-ads-plan` and
`x-ads-budget` are the X Pixel check, X traffic in Analytics, the campaign plan and budget pacing. Every
skill that uses a tool starts with its connector's first call, `get_org_context` or `x_get_context`.

Every figure it shows from Analytics is the tool's figure, and every figure from X is
X's. A figure you give it is labelled as yours.

## Example prompts

After you sign in, ask in your own words. For example:

- "Review my X ad account: where is the money going, and is it on pace?"
- "Compare my X results this period with the one before."
- "Is my X Pixel set up in Google Tag Manager, and how do I know it fires?"
- "How much traffic did X send to my site in Google Analytics, and are my UTM tags right?"
- "Plan a campaign for our launch and draft three promoted posts under 280 characters."
- "Pause the X campaign that spent with no results, and lower that ad group's bid by 10%."

## How changes are made

AdCopilot proposes each change first. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask). On X, AdCopilot refuses a resume, or a budget or bid raise over 20% on something running, until the amount is confirmed in a second call.

## What it will not do

- Switch on what it creates in your X ad account. New campaigns and ad groups start paused, a post is promoted only into a paused ad group, and AdCopilot refuses to switch on what it created: you do that in X Ads.
- Read post text, media or audiences, or show or keep demographics, locations or targeting. To copy an ad group, it sends that ad group's own targeting back to X as X stores it, without showing or keeping it.
- Add X figures to figures from any other source.
- Publish Tag Manager. Staged tags wait for your own Submit and Publish.
- Delete anything in your X ad account, Tag Manager or Analytics. Its skills call no tool that deletes or removes, and neither connector has a tool that deletes there. The `adcopilot` connector also reaches Google Ads, where it never removes a campaign, ad or keyword in one step.
- Set up X's server-side Conversion API, write post text, set an ad group's targeting other than by copying one you have, check your ads against X's ad policies, or promise a result.

## Data

The plugin is instructions only: it runs no code and sends nothing anywhere itself. The AdCopilot connector at mcp.adcopilot.cloud reads and writes your Google products through Google's APIs with your Google sign-in.

The X Ads by AdCopilot connector at mcp.adcopilot.cloud/x/mcp reads your X ad accounts with your own X sign-in
and, if you give it write access on X, makes changes there, each proposed first. AdCopilot keeps your X sign-in
and the ad accounts it reaches with your role on each, encrypted, a keyed fingerprint of each campaign and ad
group it creates and each post it promotes, with its ID encrypted, for 90 days, and a 90-day log of which tool
ran, with no campaign data. To copy an ad group, it reads that ad group's targeting from X and sends it straight
back to X, without showing or keeping it. Results are held encrypted for up to 15 minutes, then deleted.
AdCopilot deletes your X sign-in at once when you disconnect X Ads or ask us to, within 10 days if your seat is
removed or your plan stops including X Ads, within 3 weeks if the connection stops working and you do not
reconnect it, and within 90 days of its last use if you do not use it for 80 days. If this X login is also
connected in another of your AdCopilot workspaces, it stays connected there.

When you ask your AI assistant, such as Claude or ChatGPT, AdCopilot passes these
results to it. It is made by a separate company: its terms and your settings there
decide how long it keeps them and whether it trains on them, and AdCopilot cannot see
or delete them there. X does not allow its data to be used to train AI models, so
before you ask your assistant about X Ads, turn off any setting that lets it train on
your conversations. AdCopilot is AI-powered: what your assistant says from X results
is AI-generated and may be wrong, so check it before you act on it. AdCopilot does
not train AI models on X data. How AdCopilot handles your X Ads data:
https://adcopilot.cloud/privacy#x-ads. How to connect X Ads and what each X tool
reads: https://adcopilot.cloud/docs/connect/x-ads/.

The plugin itself never contacts X. A tag you publish that loads X's pixel script from
static.ads-twitter.com does so from your own site, in your visitors' browsers, because
you chose to install it. The links in this plugin's answers to X's and Google's help
pages are for you to read. Privacy policy: https://adcopilot.cloud/privacy. Terms:
https://adcopilot.cloud/terms. Documentation: https://adcopilot.cloud/docs/.

## Support

Open an issue at https://github.com/AtromxIntelligence/adcopilot-x-ads-plugin/issues,
or write to support@adcopilot.cloud.

To report a security problem, write to support@adcopilot.cloud rather than opening a public issue.

## Version

**0.2.4 (2026-12-21)**: text only. The listing, this README, the `setup` command and the `x-connect` skill say who makes the `x` connector: X Ads by AdCopilot is AdCopilot's own, made and run by Atromx Intelligence, not by X Corp. What the connectors do is unchanged.

**0.2.3 (2026-12-18)**: text only. Sign in to `x` first: this README, the `setup` command and the skills put the X connector first, and the `adcopilot` sign-in only if you also use Tag Manager or Analytics. The Google skills say they need that sign-in, and the plan skill checks your X connection (`x_get_context`) first. The listing and the skills say that AdCopilot proposes each change first, in place of the older approval wording, and the Pixel tag is proposed first, then staged. What the connectors do is unchanged.

**0.2.2 (2026-12-11)**: text only. The skills and commands name AdCopilot's dashboard, the two connectors and X's own pages in words instead of web addresses, and the Claude Code sign-in steps name the list of MCP servers and the `x` entry under this plugin's name instead of a command. The commands read what you type after them without a placeholder. The UTM tagging is a list of four parameters, and the paid-medium rule is said in words. The X Pixel check names X's `uwt` script without its file ending and no longer names a browser add-on; its proof is X's Events Manager and Tag Manager's Preview. The `x-connect` skill says what connecting does in a few plain lines and leaves the full text to AdCopilot's connect page, its docs and its privacy policy; what your AI assistant keeps is said with every X answer and in this README. The tools, the two connectors and what each skill and command does are as in 0.2.1.

**0.2.1 (2026-12-04, written against AdCopilot v2.46.52, X changes live since 2026-12-03)**: names the six change tools the X connector serves beside its twelve reads and reviews, 18 X tools in all: `x_set_status`, `x_update_budget`, `x_update_bid`, `x_create_campaign`, `x_create_ad_group` and `x_promote_post`. A new skill, `x-changes`, proposes each change with its before and after and asks for your yes in the conversation; new campaigns and ad groups are created paused, for you to switch on in X Ads. The sentence every skill and command opens with, this README, the manifest and the marketplace entry no longer say read only, and the review, plan and budget skills offer `x-changes` where a pause, a budget or a bid fits.

**0.2.0 (2026-11-25, written against AdCopilot v2.46.45, live since 2026-11-25)**: adds the X Ads by AdCopilot connector (`x`, at https://mcp.adcopilot.cloud/x/mcp) beside `adcopilot`, with seven reads and five review tools for your X ad accounts, all read only. New skills `x-connect` and `x-review`, a new `review` command, and `setup` covers both sign-ins. The four 0.1 skills show X's own figure beside Analytics figures for X traffic, each source named, never added together. Results by day and by placement.

**0.1.2 (2026-11-05)**: text only. The plugin folder now holds only the files Claude loads. The skills take what AdCopilot suggests doing next as information and keep to their own steps, each skill's description names X Ads and AdCopilot, and this README says where to report a security problem.

**0.1.1 (2026-10-26, written against AdCopilot v2.44.0, live since 2026-10-22)**: text only. The sentence about your X ad account, which every skill and command opens with, now says only: it does not read your X ad account. The skills, the commands, the tools they name and the connector are as in 0.1.0.

**0.1.0 (2026-10-23, written against AdCopilot v2.44.0, live since 2026-10-22)**: the first release. Three commands and four skills for X Ads: the X Pixel check and staging in Google Tag Manager, X traffic and key events in Google Analytics (GA4) with UTM checks, campaign plans and post drafts, and budget pacing math. It reads no X ad account. X's help pages were checked on 23 October 2026.

## Licence

MIT. See the LICENSE file.
