---
name: Job postings scraper (SMM / Video editor)
description: Use when someone wants weekly SMM, social media and video editor job postings collected from LinkedIn, Instagram and Threads into one Google Sheet, or wants an Instagram account's feed trained to show more hiring posts.
---

# Collecting SMM / Video editor job postings in a Google Sheet

A skill for a scraper bot: every week it collects fresh job postings from LinkedIn, Instagram, and Threads into ONE Google Sheet, and (optionally) trains the Instagram feed daily so it shows more job posts. Works with any Grok Bot that has Shell, a browser on the box (computerUse), and a Google Sheets connector.

## 0. First-time setup (once, ask the user)
Ask and save to the bot's memory (workstream), not in this skill:
1. **Sheet**: a link to the Google Sheet (or create one and never create new ones again). Tabs: `LinkedIn`, `Instagram`, `Threads`, `Instructions`.
2. **Roles** (defaults): Video editor (TOP PRIORITY: Reels/TikTok/short-form/YouTube/podcast editor), Social media specialist / manager / coordinator, social media management, social content creator, digital marketing with a social media focus, communications manager, PR coordinator, social media intern.
3. **Regions**: by default only the USA, Canada, and Europe (including the UK and Ukraine; remote at companies based there). `unknown` is allowed for English-language posts that look Western. Exclude India, Pakistan, Asia, the Middle East, Africa, Latin America, Turkey, and Australia.
4. **Instagram account** logged into the bot's browser (login ONLY through a secure form / vault, never in chat). A separate work account is better, so you don't disrupt the main account's algorithm.
5. **What is allowed on Instagram** (ask explicitly): saving to the «Jobs» collection? liking? Feed training?
6. Report language, time zone, target (for example, 30+ job postings per week).
Then create the routines (section 6).

## 1. Screening rules (for all sources)
- Only THOSE WHO ARE HIRING: companies, as well as individuals, creators, and small brands looking for a video editor or SMM.
- Exclude: job seekers, video editors advertising their own services, closed applications, assistants, copywriters, HR, sales, and unrelated posts.
- Exclude posts ONLY about a UGC creator or ONLY about a videographer (mixed posts that include a video editor stay).
- Invent nothing: every row must have a real link to the post or job posting.
- Mention video editors first in reports.

## 2. Sheet: columns and write rules
Columns A–L: `Collected date | Platform | Role | Company / account | Location / Remote | Type (full-time/part-time/contract/freelance) | Pay | How to apply (link/email/DM) | Link | Published date | Keyword | Country`.
- Country: `unknown` if not stated; `(assumption)` if inferred from context.
- Local copy: `master.csv` on the box (working folder, for example `/workspace/jobs_scraper/`). Write new rows to master.csv IN THE SAME STEP as the sheet.
- Deduplication: by normalized URL (strip `?query`, `#`, trailing `/`, `www.`, lowercase; for LinkedIn, by job id) and by the account+role pair, against ALL tabs and master.csv.
- Each platform only in its own tab; never create new sheets or tabs for a week.
- After appending: sort the tab by column J descending, extend the filter to the full range, wrap data rows and leave them not bold, keep the header bold and frozen.
- Before a large append, back up master.csv (`master.backup_<date>.csv`).

## 3. LinkedIn (no login, Python script)
LinkedIn guest API, no account:
- Search: `https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<KW>&location=<LOC>&f_TPR=r604800&start=<0,25,50…>` (r604800 = last 7 days).
- Details: `https://www.linkedin.com/jobs-guest/jobs/api/jobPosting/<job_id>` (employment type, pay, description).
- Locations: United States, Canada, United Kingdom, European Union, Germany, Ukraine.
- Keywords: social media specialist/manager/coordinator, video editor, video editing, short form video editor, social media management, social media intern, content creator, communications manager, PR coordinator, community manager social media.
- Title filter (regex): INCLUDE `social media|socials|video edit|editor.*(video|reels|short)|content creator|content (manager|specialist|coordinator|producer)|digital (marketing|content|media)|communications? (manager|coordinator|specialist)|\bpr (coordinator|manager)|public relations|community manager|tiktok|reels`; EXCLUDE `assistant|staff writer|copywriter|\bhr\b|recruit|sales|software engineer|developer|accountant|\bdirector|vice president|\bvp\b|\bhead of\b`.
- Discard locations outside the allowed regions BEFORE requesting details; discard rows with pay in INR/PKR, etc.
- Pause 1–2 s between requests; this is the largest source (hundreds of rows per week).

## 4. Threads (no login, curl)
Threads search pages return posts if requested with a Googlebot User-Agent. Script:
```python
import re,json,sys,subprocess,urllib.parse,time,datetime
UA="Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
A="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789-_"
def sc2date(sc):
    n=0
    for ch in sc: n=n*64+A.index(ch)
    return datetime.datetime.fromtimestamp(((n>>23)+1314220021721)/1000,datetime.timezone.utc).date()
pat=re.compile(r'"caption":\{"text":"((?:[^"\\]|\\.)*)".{0,600}?"code":"([A-Za-z0-9_-]{11})".{0,40}?"permalink":"([^"]+)"',re.S)
out={}
for q in sys.argv[1:]:
    if q.startswith('tag:'): url='https://www.threads.com/tag/'+q[4:]
    elif q.startswith('@'): url='https://www.threads.com/'+q
    else: url='https://www.threads.com/search?q='+urllib.parse.quote(q)+'&serp_type=recent'
    h=subprocess.run(['curl','-sL','--max-time','40','-A',UA,url],capture_output=True,text=True).stdout
    for m in pat.finditer(h):
        try: t=json.loads('"'+m.group(1)+'"')
        except Exception: t=m.group(1)
        out[m.group(2)]=dict(url=m.group(3).replace('\\/','/'),text=t,date=str(sc2date(m.group(2))),q=q)
    time.sleep(2)
json.dump(out,open('threads_raw.json','w'),ensure_ascii=False,indent=1)
```
Queries: `"hiring video editor" "need a video editor" "short form editor" "youtube editor" "hiring smm" "content editor" "social media coordinator" tag:socialmediamanager tag:videoeditor tag:contentcreator`. Then manually filter out noise using the rules from section 1 and keep posts from the last ~7–14 days. The date of any Instagram/Threads post is decoded from the shortcode with the `sc2date` function.

## 5. Instagram (main source, via the bot's browser)
All work is done in the browser through a computerUse subagent (only one at a time). The account is already logged in.
**Where to look (best first):**
1. Home feed: scroll for a long time; «Suggested for you» surfaces «We're hiring» posts (there are more of them after feed training).
2. Hashtag grids: #werehiring, #wearehiring, #socialmediajobs, #socialmediamanagerjobs, #hiringvideoeditor, #videoeditorjobs, #contentcreatorjobs, #smmjobs. (`/explore/tags/<tag>/` now redirects to `/explore/search/keyword/?q=%23tag`; this works.)
3. Keyword search (via a keyword URL; ordinary search shows accounts, not posts): «we're hiring video editor», «we're hiring content creator», «content creator wanted», «social media manager wanted», «social media coordinator», «video editor».
4. Explore.
The queries «reels editor», «tiktok editor», «hiring editor» mostly return India or the Middle East, so they are of little use. Google or web search for Instagram yields almost nothing. Do not go through a fixed list of «job board» accounts.

**Account safety (required):**
- Open posts by CLICKING a tile in the grid or feed, NOT by navigating to a direct `/p/` URL: mass direct navigations trigger HTTP 429.
- Keep a human pace, a few seconds between actions. On «Try again later», an action block, or a 429, stop immediately and report it.
- NEVER tap «Not interested» (otherwise other relevant posts will disappear from the feed).
- No follows, comments, reposts, or DMs.
- Save to the private «Jobs» collection (create it if it does not exist) only with the user's permission. The interface often puts saved posts into «All posts» first, so check that the post is actually in «Jobs», or add it there (Jobs → «...» → Add from saved).

For each relevant post, record the real URL, account, role, country, date (from the shortcode), how to apply, whether it is a video editor role, and the source; save to `ig_<date>.json`, then to the sheet following the rules in section 2.

## 6. Recurring runs (routines, create with the user's permission)
**A. Weekly collection** (for example, Monday at 9:00 local time): LinkedIn (section 3), Threads (section 4), Instagram (section 5, target 40+ from Instagram specifically), append to the sheet (section 2), report: how many new rows per platform, how many of them are video editors, a link to the sheet, and what broke.
**B. Instagram feed training** (weekdays, ~30 min a day, only if the user has allowed likes):
- On EVERY hiring post («we're hiring», «now hiring», «join our team», images with a job posting), like it and save it to «Jobs», any role and country, with no keyword filter. The algorithm will start showing more job postings.
- Do not like or save posts that are not about hiring. All safety rules from section 5 apply.
- Only relevant posts go into the sheet (section 1).
- Report (2–3 sentences): how many were liked and saved, how many rows were added (of which video editors), the approximate share of job postings in the home feed, and whether there were any blocks.

## 7. Common problems and fixes
- The feed is not personalized at first (0 job postings); hashtags and search provide the main haul, and after a few days of training the share of job postings in the feed rises (from ~0% to ~20–30%).
- 429 on Instagram: stop for the day; the next day, open posts only by clicking.
- The script does not write to Google Sheets itself; the bot appends via the Google Sheets connector (rows in batches of ~300, URLs without USER_ENTERED conversions).
- Do not run several computerUse sessions at the same time.

