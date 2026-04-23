### phase 1
```raw
Fetcher → Kafka (news_urls)
        ↓
     Scraper → Kafka (raw_news)
                      ↓
                   HDFS
```