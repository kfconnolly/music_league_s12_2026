A quantitative breakdown of the Inky's 12th season of Music League.

data cleaning 
  - 

- files combine tables and add flags (some data added manually, like more comprehensive genres and charting positions)

- **What's Available Where**
  - ✅️   Music League subscribers can download the data for an entire season in 1 click; includes submissions, votes, other ML metadata, and the Spotify URI
  - ✅️   Spotify API is still going strong; [Audio Features](https://developer.spotify.com/documentation/web-api/reference/get-audio-features) and [Genres](https://developer.spotify.com/documentation/web-api/reference/get-recommendation-genres) available
  - ✅️   Spotify Streams not available through Spotify API, so using the Spotify Play Count Scraper on Apify (console for manual inputs, API access docs)
  - Some other potential non-Spotify APIs (from this StackOverflow thread and elswhere):
    - plays — https://apify.com/beatanalytics/spotify-play-count-scraper
      - https://docs.apify.com/api/v2/actors-actor-runs

    - plays — https://rapidapi.com/music-metrics-music-metrics-default/api/spotify-track-streams-playback-count1
    - monthy listeners — https://apify.com/augeas/spotify-monthly-listeners
    - 👉️ can try [Spotify's 'popularity' measure](https://developer.spotify.com/documentation/web-api/reference/get-track) instead, but not exactly the same


  - ❌️   Billboard Charts may or may not be available via an API, needs more research
    - ❌️ Only reasonable scraper I could find doesn't work because Billboard now requires a pro account to even see the lists on the website. So this scraper is essentially deprecated. No other viable, free option at this moment. 
    - 👉️ in interim, use ChatGPT to get list of results
    - There's no current Hex feature that executes a Hex agent call from a cell, need to execute via the chat; otherwise could have automated adding the results from the agent

  - ❌️ Can't get Spotify genres for all artists
    - Manual method here ensures that more artists get genres assigned AND that we like/agree with the genre assignment
    - Since we can't get these ahead of the Hex final export, will have to add any genre-related flags after the Hex file has been downloaded/added to Google Sheet (is_rock, is_pop,etc) 

  - Other Resources
    - https://www.ottscrape.com/best-methods-scrape-billboard-spotify-data-with-python.php


data exploration 
  -
- files create further aggregations and taste pairwise matches


Google Sheets
  -
- [Music League exports](https://docs.google.com/spreadsheets/d/1jsHIk9ymsPrXhAMWlmIwVqPfSwlwOyfP4d7GSB7Kcl8/edit?gid=0#gid=0)
- [Combined data set with additional metadata](https://docs.google.com/spreadsheets/d/1GDjZQrE5pzJbsBVMeKAg46-4EuodaEAupTP_tLck-Ho/edit?gid=2017272617#gid=2017272617)
