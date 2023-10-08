Currently, there is *no rate limiting* by Locksmith. I plan on doing this soon, however.

# The Plan

Rate limiting is one of the most important parts of a strong authentication system. There are many ways of circumventing and I'm sure no system can be perfect (like everything security). That being said, my general plan is as such:

- Login lockout policies
    - If multiple failed login attempts occur on a specific user, lock the account.
    - If the lockout came from an IP that has never been used before, still allow the user to login IF their IP has been used before to login with, and has a high trust score (e.g. never/hardly rate limited in the past, etc)
- Rate limit based on IP addresses
    - If one IP address is making mass requests to Secured endpoints, block the IP from accessing any endpoint for a few minutes.
- Rate limit specific endpoints
    - If one endpoint is getting hit with a bunch of requests from separate IP addresses, only allow "Trusted IPs" to be used to access.
- Rate limit Tor access
    - Track the number of requests coming from Tor endpoints. If there is a sudden spike, block access from Tor.
    - Or block Tor access altogether
- Rate limit users
    - If one user is
- If a distributed non-Tor bruteforce is being attempted, only allow Trusted IPs from users who have already logged in before, and who have a high trust score.

## What defines an IP/user "Trust Score"?

The age of the account + how many times the rate limit has been reached.
