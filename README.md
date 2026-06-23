[Google Maps Reviews Scraper](https://apify.com/supreme_coder/google-maps-reviews-scraper?fpr=data)

An Apify actor for extracting Google Maps reviews, at scale, with rich output including author information, review texts, ratings, review dates, images, and more.

This actor lets you automate the process of scraping Google Maps reviews for any business, location, or search query. It supports flexible input (query, place ID, or direct URL), robust error handling, and proxy support for reliable large-scale crawling.

---

## Features

- 🔍 **Flexible place search:** Query by business name, map URL, or place IDs
- 📋 **Extract detailed reviews:** Get review texts, authors, dates, ratings, images, and reviewer profiles
- 🏢 **Complete place information:** Collect address, contact info, website, rating, and review count
- 🍀 **Automatic pagination:** Gather hundreds or thousands of reviews per place
- 🚦 **Advanced filtering:** Sort reviews by date or rating, limit review count
- 🌐 **Proxy and rate limit handling:** Reliable scraping through proxies, realistic headers, and retries

---

## Sample Input

**INPUT.json**

```
{
  "limitPerSource": 3,
  "sortOrder": "NEWEST",
  "searchQuery": "PVR",
  "urls": [
    "https://www.google.com/maps/place/Nexus+Mall+Koramangala/@12.934692,77.3227301,11z/data=!4m10!1m2!2m1!1small!3m6!1s0x3bae144d859731bb:0x7be523c4ee2a1b09!8m2!3d12.934692!4d77.6111212!15sCgRtYWxsWgYiBG1hbGySAQ9zaG9wcGluZ19jZW50ZXLgAQA!16zL20vMGZ4dGM1?entry=ttu&g_ep=EgoyMDI1MTAyNi4wIKXMDSoASAFQAw%3D%3D"
  ]
}
```

**How it works:**

- Each item in `"urls"` should be url copied from address bar of a place or business in google maps
- Reviews for each place are extracted up to `limitPerSource` limit.
- Reviews are sorted by `sortBy` (can be "newest", "highestRating", etc.)
- You can also include search term to filter reviews matching this search term

---

## Sample Output

Each output (per review) will look like:

```
{
  "review_id": "Ci9DQUlRQUNvZEN...",
  "time": {
    "published": 1761833121285892,
    "last_edited": 1761833121285892
  },
  "author": {
    "name": "Rohit Roy",
    "profile_url": "https://lh3.googleusercontent.com/a/...",
    "url": "https://www.google.com/maps/contrib/115714344383841533464?hl=en",
    "id": "115714344383841533464",
    "total_reviews": 5,
    "total_photos": 32,
    "contributor_info": "Local Guide · 5 reviews"
  },
  "review": {
    "rating": 5,
    "text": "Nexus Mall Koramangala (formerly known as Forum Mall) continues to be one of Bengaluru’s...",
    "language": "en"
  },
  "images": [
    {
      "id": "CIABIhDSeCjb19tG-SsipYC_GZuC",
      "url": "https://lh3.googleusercontent.com/grass-cs/ACke6TigCSE-Br7xjuaJfZLcNQ2r7pZsbWenTc4ws45hRUSR_EiK_YlCTsKMDu6xvm8c5LtR4KIn2odKxlGU7bTHw8PXFfnuQ7rJKocb8ArN3psPSvDiyfxA6PbDmhHnz54U9i2j-0jMeD36SMWI=k-no",
      "size": { "width": 4032, "height": 3024 },
      "location": {
        "friendly": "Nexus Mall Koramangala",
        "lat": 12.93469196421929,
        "long": 77.61112119202377
      },
      "caption": "Inside "
    }
    // ... More images
  ],
  "source": "Google",
  "inputUrl": "https://www.google.com/maps/place/Nexus+Mall+Koramangala/",
  "page": 1
}
```

*Each dataset record includes review info, author details, all review images (with geolocation), and full context for reproducibility.*

---

## Legal & Ethical Use

This actor is intended for research and legitimate business intelligence.

**Always comply with:**

- Google’s Terms of Service
- Local laws and data privacy regulations