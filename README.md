# Social Media APIs That Actually Work

<div align="center">

**Stop paying for broken scrapers. Start building real shit.**

![APIs](https://img.shields.io/badge/APIs-47+-blue?style=for-the-badge)
![Platforms](https://img.shields.io/badge/Platforms-6-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Battle%20Tested-brightgreen?style=for-the-badge)

</div>

---

This isn't another list of affiliate links. This is real, working knowledge from someone who's built production systems that scrape and post to social media at scale.

**What you'll find here:**
- Actual endpoint patterns (not just "this API exists")
- Rate limits that matter
- Anti-ban strategies that work
- Free alternatives to expensive tools
- Code examples you can copy-paste

---

## Table of Contents

- [Twitter/X](#twitterx)
- [Instagram](#instagram)
- [TikTok](#tiktok)
- [LinkedIn](#linkedin)
- [YouTube](#youtube)
- [Facebook](#facebook)
- [Multi-Platform Tools](#multi-platform-tools)
- [Gotchas & War Stories](#gotchas--war-stories)

---

## Twitter/X

### Official API (v2)

| Tier | Price | Tweets/mo | Read | Write |
|------|-------|-----------|------|-------|
| Free | $0 | 1,500 | Limited | Yes |
| Basic | $100/mo | 10,000 | Yes | Yes |
| Pro | $5,000/mo | 1M | Yes | Yes |
| Enterprise | $$$ | Unlimited | Yes | Yes |

**Endpoint Pattern:**
```
https://api.twitter.com/2/tweets
https://api.twitter.com/2/users/:id/tweets
https://api.twitter.com/2/tweets/search/recent
```

**Best for:** Posting, basic reading, building Twitter bots

**Gotcha:** Free tier is basically useless for scraping. Only good for posting.

---

### Scraping Alternatives (No Official API)

#### Nitter Instances (FREE)
Self-hosted Twitter frontend that exposes RSS feeds.

```python
# Get user tweets as RSS
import feedparser
feed = feedparser.parse("https://nitter.net/elonmusk/rss")
for entry in feed.entries:
    print(entry.title, entry.link)
```

**Status:** Hit or miss. Instances go down frequently.

**Working instances (as of 2025):**
- `nitter.net`
- `nitter.privacydev.net`
- `nitter.poast.org`

---

#### RapidAPI Twitter Scrapers

| API | Price | Rate Limit | Reliability |
|-----|-------|------------|-------------|
| Twitter154 | $0-50/mo | 100-1000/day | Good |
| TwitterAPI.io | $30/mo | 500/day | Decent |
| Twttrapi | $0-100/mo | Varies | Good |

**Example (Twitter154):**
```python
import requests

url = "https://twitter154.p.rapidapi.com/user/tweets"
headers = {
    "X-RapidAPI-Key": "YOUR_KEY",
    "X-RapidAPI-Host": "twitter154.p.rapidapi.com"
}
params = {"username": "elonmusk", "limit": 20}

response = requests.get(url, headers=headers, params=params)
tweets = response.json()
```

---

#### Apify Twitter Actors

| Actor | Price | Best For |
|-------|-------|----------|
| Twitter Scraper | ~$5/1k tweets | Bulk historical |
| Tweet Flash | ~$2/1k tweets | Real-time |
| Twitter Search | ~$3/1k tweets | Keyword search |

**When to use:** Large-scale historical scraping. Not for real-time.

---

### Posting to Twitter/X

#### Tweepy (Official SDK)
```python
import tweepy

client = tweepy.Client(
    consumer_key="...",
    consumer_secret="...",
    access_token="...",
    access_token_secret="..."
)

# Post a tweet
client.create_tweet(text="Hello from Python!")

# Reply to a tweet
client.create_tweet(
    text="This is a reply",
    in_reply_to_tweet_id="1234567890"
)
```

#### With Media
```python
# v1.1 API still needed for media upload
auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)
api = tweepy.API(auth)

# Upload media
media = api.media_upload("image.png")

# Tweet with media (v2)
client.create_tweet(text="Check this out!", media_ids=[media.media_id])
```

---

## Instagram

### Official API (Graph API)

**Requirements:**
- Facebook Business account
- Instagram Professional account (Business or Creator)
- App review for most permissions

**What you CAN do:**
- Post photos/videos/reels (Content Publishing API)
- Read your own insights
- Read comments on your posts
- Basic profile info

**What you CAN'T do (without scraping):**
- Read other users' posts
- Get follower lists
- DM automation
- Bulk data extraction

---

### Instagram Scraping Options

#### Instaloader (FREE - Python)
```bash
pip install instaloader
```

```python
import instaloader

L = instaloader.Instaloader()

# Login for better rate limits (optional but recommended)
L.login("your_username", "your_password")

# Download profile
L.download_profile("target_username", profile_pic_only=False)

# Get posts programmatically
profile = instaloader.Profile.from_username(L.context, "target_username")
for post in profile.get_posts():
    print(post.date, post.caption, post.likes)
```

**Rate limits:** ~200 requests/hour without login, more with login

**Gotcha:** Instagram WILL ban accounts used for heavy scraping. Use burner accounts.

---

#### RapidAPI Instagram Scrapers

| API | Price | Best For |
|-----|-------|----------|
| Instagram Scraper API | $0-50/mo | Profiles, posts |
| Instagram Bulk Scraper | $30/mo | Hashtag scraping |
| Real-Time IG | $50/mo | Stories, reels |

---

#### Apify Instagram Actors

| Actor | Price | Best For |
|-------|-------|----------|
| Instagram Scraper | ~$5/1k posts | Profile scraping |
| Instagram Hashtag | ~$5/1k posts | Hashtag research |
| Instagram Comments | ~$3/1k comments | Engagement analysis |

---

### Posting to Instagram

#### Official Way (Graph API)
```python
import requests

# Step 1: Create media container
container = requests.post(
    f"https://graph.facebook.com/v18.0/{ig_user_id}/media",
    params={
        "image_url": "https://example.com/image.jpg",
        "caption": "Posted via API!",
        "access_token": access_token
    }
)
creation_id = container.json()["id"]

# Step 2: Publish
requests.post(
    f"https://graph.facebook.com/v18.0/{ig_user_id}/media_publish",
    params={
        "creation_id": creation_id,
        "access_token": access_token
    }
)
```

#### Unofficial (Browser Automation)
```python
from instagrapi import Client

cl = Client()
cl.login("username", "password")

# Post photo
cl.photo_upload("photo.jpg", "Caption here!")

# Post reel
cl.clip_upload("video.mp4", "Reel caption!")
```

**Warning:** Unofficial methods risk account bans. Use at your own risk.

---

## TikTok

### Official API (TikTok for Developers)

**Tiers:**
- Research API (academics only)
- Commercial API (approved businesses)
- Login Kit (OAuth)

**Reality:** Getting approved is a nightmare. Most people use scrapers.

---

### TikTok Scraping Options

#### TikTok-Api (Python - FREE)
```bash
pip install TikTokApi
playwright install
```

```python
from TikTokApi import TikTokApi

with TikTokApi() as api:
    # Get trending videos
    for video in api.trending.videos(count=30):
        print(video.desc, video.stats)

    # Get user videos
    user = api.user(username="tiktok")
    for video in user.videos(count=30):
        print(video.desc)
```

**Gotcha:** Breaks frequently. TikTok updates their anti-bot measures constantly.

---

#### RapidAPI TikTok Scrapers

| API | Price | Reliability |
|-----|-------|-------------|
| TikTok Scraper | $0-30/mo | Decent |
| Tokapi | $50/mo | Good |
| TikTok Data | $30/mo | Decent |

---

#### Apify TikTok Actors

| Actor | Price | Best For |
|-------|-------|----------|
| TikTok Scraper | ~$5/1k videos | Bulk download |
| TikTok Hashtag | ~$5/1k videos | Trend research |
| TikTok Profile | ~$3/profile | Creator analysis |

---

## LinkedIn

### Official API

**Reality check:** LinkedIn's API is extremely locked down. You need:
- LinkedIn Developer account
- App approval
- Company page admin access (for most features)

**What's actually available:**
- Share API (post to your feed)
- Profile API (read YOUR profile)
- Organization API (company page management)

**What's NOT available without scraping:**
- Other people's profiles
- Search results
- Connection lists
- InMail automation

---

### LinkedIn Scraping Options

#### Proxycurl (Paid - Best Quality)
```python
import requests

api_key = "YOUR_API_KEY"
headers = {"Authorization": f"Bearer {api_key}"}

# Person profile
response = requests.get(
    "https://nubela.co/proxycurl/api/v2/linkedin",
    params={"url": "https://linkedin.com/in/williamhgates"},
    headers=headers
)
profile = response.json()
```

**Pricing:** ~$0.01-0.03 per profile

---

#### LinkedIn Sales Navigator Scrapers

| Tool | Price | Data |
|------|-------|------|
| Phantombuster | $59+/mo | Profiles, searches |
| Dux-Soup | $15+/mo | Automation + scraping |
| Linked Helper | $15+/mo | Full automation |

---

#### Apify LinkedIn Actors

| Actor | Price | Best For |
|-------|-------|----------|
| LinkedIn Scraper | ~$10/1k profiles | Bulk profiles |
| LinkedIn Search | ~$5/1k results | Lead lists |
| LinkedIn Company | ~$5/1k companies | B2B research |

---

### Posting to LinkedIn

#### Official Share API
```python
import requests

headers = {
    "Authorization": f"Bearer {access_token}",
    "Content-Type": "application/json",
}

post_data = {
    "author": f"urn:li:person:{person_id}",
    "lifecycleState": "PUBLISHED",
    "specificContent": {
        "com.linkedin.ugc.ShareContent": {
            "shareCommentary": {"text": "Check out my new post!"},
            "shareMediaCategory": "NONE"
        }
    },
    "visibility": {"com.linkedin.ugc.MemberNetworkVisibility": "PUBLIC"}
}

requests.post(
    "https://api.linkedin.com/v2/ugcPosts",
    headers=headers,
    json=post_data
)
```

---

## YouTube

### Official API (Data API v3)

**Pricing:** FREE with quota limits

| Quota | Daily Limit |
|-------|-------------|
| Default | 10,000 units |
| Search | 100 units/request |
| Video details | 1 unit/request |
| Comments | 1-2 units/request |

**What you can do:**
- Search videos
- Get video details, stats, comments
- Manage your own channel
- Upload videos (with OAuth)

```python
from googleapiclient.discovery import build

youtube = build("youtube", "v3", developerKey="YOUR_API_KEY")

# Search videos
request = youtube.search().list(
    part="snippet",
    q="python tutorial",
    maxResults=10
)
response = request.execute()

# Get video stats
request = youtube.videos().list(
    part="statistics,snippet",
    id="dQw4w9WgXcQ"
)
response = request.execute()
```

---

### YouTube Scraping (Beyond Quota)

#### yt-dlp (FREE)
```bash
pip install yt-dlp
```

```python
import yt_dlp

# Get video info without downloading
ydl_opts = {"quiet": True, "extract_flat": True}
with yt_dlp.YoutubeDL(ydl_opts) as ydl:
    info = ydl.extract_info(
        "https://youtube.com/watch?v=dQw4w9WgXcQ",
        download=False
    )
    print(info["title"], info["view_count"])

# Download video
ydl_opts = {"format": "best"}
with yt_dlp.YoutubeDL(ydl_opts) as ydl:
    ydl.download(["https://youtube.com/watch?v=dQw4w9WgXcQ"])
```

---

#### Transcript Extraction (FREE)
```bash
pip install youtube-transcript-api
```

```python
from youtube_transcript_api import YouTubeTranscriptApi

transcript = YouTubeTranscriptApi.get_transcript("dQw4w9WgXcQ")
full_text = " ".join([t["text"] for t in transcript])
print(full_text)
```

---

## Facebook

### Official API (Graph API)

**Reality:** Heavily restricted since Cambridge Analytica.

**What you CAN do:**
- Manage your pages
- Post to pages you admin
- Read page insights
- Manage ads

**What you CAN'T do:**
- Scrape public profiles
- Access friends lists
- Read private data

---

### Facebook Scraping

Facebook scraping is the hardest of all platforms. They actively detect and block scrapers.

**Options:**
- Apify Facebook actors (expensive, unreliable)
- Browser automation with residential proxies
- Manual data export from your own account

**Honest take:** Unless you absolutely need Facebook data, focus on other platforms.

---

## Multi-Platform Tools

### Apify
- **Best for:** Large-scale, scheduled scraping
- **Pricing:** Pay per compute unit
- **Platforms:** All major social networks

### Phantombuster
- **Best for:** LinkedIn + Twitter automation
- **Pricing:** $59-399/mo
- **Standout:** Pre-built "phantoms" for common tasks

### RapidAPI
- **Best for:** Quick API access, testing
- **Pricing:** Varies by API
- **Standout:** Huge marketplace, easy to switch providers

### Brightdata (formerly Luminati)
- **Best for:** Enterprise-scale scraping
- **Pricing:** $$$
- **Standout:** Best proxy network, pre-built datasets

---

## Gotchas & War Stories

### Rate Limits That'll Get You Banned

| Platform | Safe Rate | Danger Zone |
|----------|-----------|-------------|
| Twitter | 50 req/15min | 100+ req/15min |
| Instagram | 200 req/hour | 500+ req/hour |
| TikTok | 100 req/min | 300+ req/min |
| LinkedIn | 100 req/day | 500+ req/day |

### Anti-Ban Strategies

1. **Rotate proxies** - Residential > Datacenter
2. **Randomize delays** - Don't be a metronome
3. **Use multiple accounts** - Spread the load
4. **Respect robots.txt** - Sometimes
5. **Mimic human behavior** - Random scrolls, pauses

### When Shit Breaks

- **429 Too Many Requests** - Back off, add delays
- **403 Forbidden** - IP banned, rotate proxy
- **Login required** - Session expired, re-auth
- **Empty responses** - Structure changed, update selectors

---

## Want to Build Real Projects With These APIs?

Join **The Agentic Advantage** - I'll show you how to turn these APIs into real applications that generate leads, automate outreach, and make money.

[Join The Agentic Advantage](https://www.skool.com/ai-elite-9507/about?ref=67521860944147018da6145e3db6e51c)

---

## Contributing

Found a working API that's not listed? Open a PR.

Found a broken one? Open an issue.

---

## License

MIT - Do whatever you want with this.
