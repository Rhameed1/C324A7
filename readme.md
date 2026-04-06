# A7 - Week 10

## How to run

Exact terminal command -> python3 -m http.server 4040

URL -> 'http://localhost:4040/'

## Failure modes identified 

1. Network Failure - if the user is offline (trigger: problem with user's internet), without the handling the website stays loading. 

2. Request Timeout - too slow to respond (trigger: accepts connection but does not respond), user does not know what went wrong.

3. Error Response - JSON file is not being accessed (trigger: file renamed or moved), no cards are visible. 

## Failure modes handled 

1. Network - try/catch implemented in api.js file. "Network error" message displayed with a retry button. 

2. Request Timeout - AbortController implemented in api.js. "Server error" message displayed with a retry button. 

3. Error Response - if statement implemented in api.js, if response is not ok we throw a HTTP error. Retry button in place.   

## What I tested

1. Simulated going offline from the network tab in DevTools. Confirmed message was being shown. 

2. Went back to No Throttling and pressed the Retry button on the error message. 

3. Played around with the value of the TIMEOUT const by making it extremely fast to confirm teh error message appeared.

4. Changed the name of the JSON file to get an error. 

5. Played around with the STALE const. 

## Debugging steps used 

Mainly used to DevTools to catch any syntax errors, like having duplicate imports or missing an export. Some errors are not appearing so I inspected the api.js, state.js, and render.js files. 