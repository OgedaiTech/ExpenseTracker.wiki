How it works now:
User logs in → gets 15-min access token + 7-day refresh token
User navigates pages or makes API calls → activity is recorded automatically
When token is about to expire (< 2 min left):
If user was active in last 5 minutes → token refreshes automatically
If user was idle > 5 minutes → token expires, user gets logged out
True sliding expiration: active users stay logged in, idle users get logged out!
This is exactly like the cookie SlidingExpiration = true behavior you had before!