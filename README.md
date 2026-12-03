# Our Islamic Archive

ইসলামিক রিসোর্স সংগ্রহশালা — লেকচার, সিরিজ, কোর্স, বই, পিডিএফ, অডিও, ভিডিও — সব এক জায়গায়।

Live: https://mdtowfiqul.github.io/our-islamic-archive/

## How it works

- Resources live as posts in the Facebook group: https://facebook.com/groups/963422407394224/
- This repo is the searchable directory. Each resource is one block in `_data/resources.yml`.
- Cards show a Facebook button when `fb_link` is set, a web button when `web_link` is set, and a Telegram button only when `telegram_link` is set (none are set yet).
- The Telegram channel (https://t.me/islamic_resource_library) is for announcements and community — it is not where the files live.

## Add a resource

1. Post the resource in the Facebook group (https://facebook.com/groups/963422407394224/) and copy the post's permalink.
2. Open `_data/resources.yml` in the repo (web editor), add a block following the commented format at the top of the file, putting the permalink in `fb_link` (and a Telegram link in `telegram_link` only if the same resource is also posted on Telegram).
3. Commit — the site rebuilds in a minute or two.

Categories: পিডিএফ, অডিও/ভিডিও লেকচার, ফেসবুক, ইসলামিক এপস ও সফটওয়্যার, ইউটিউব, অনলাইনে শিখি, ওয়েবসাইট ও ব্লগ, রমাদান, ইসলামিক ওয়ালপেপার ও ফটো, আল কুরআন.
New categories can be added freely — the filter chips are generated from the data file.
