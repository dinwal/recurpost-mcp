# Changelog

Notes for versions before 3.0.0 are on the [GitHub releases](https://github.com/dinwal/recurpost-mcp/releases) page.

## [3.0.0](https://github.com/dinwal/recurpost-mcp/compare/v2.0.0...v3.0.0)

Breaking: YouTube is no longer available through the RecurPost API.

- Remove the `youtube_options` endpoint, every `yt_` parameter (`yt_message`, `yt_title`, `yt_category`, `yt_privacy_status`, `yt_playlists` and the rest) and the YouTube link of `connect_social_account_urls`. YouTube channels are no longer listed
- A YouTube request is answered with a plain text that says why and where to do it in RecurPost (posting, reports or inbox) instead of an error
- New endpoints through `find_endpoints` and `call_endpoint`: `inbox_hide_comment` and `inbox_unhide_comment` for comments on Instagram posts, `workflow_card_comment_edit` and `workflow_card_comment_delete`. The catalog holds 304 endpoints (was 301)
- Instagram: `in_alt_text` (alternative text per image) and `in_comments_disabled` (turn off commenting) on every endpoint that takes post content; a carousel takes up to 20 media and several videos
- Threads: `th_made_with_ai` labels the post as made with AI
- Parameter descriptions follow the current limits: up to 20 images on TikTok, 10 on Bluesky and 5 on Pinterest (2 to 5 images post as one carousel Pin)
