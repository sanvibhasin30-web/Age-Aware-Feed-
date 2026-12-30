# A Feed That Grows Up With You

A prototype of an age-aware social media feed: age decides what you see and how long you can scroll, and the rules change as you grow.

## Problem
Children spend hours on endless feeds that are not designed around their age.

## What the demo does
- Works out the age band from the date of birth (6–8, 9–12, 13–15, 16–17, 18+)
- Asks for a separate password for each band
- Filters sample posts by age
- Applies a daily limit (30, 45, 60, 90 minutes; none for 18 and above)

## Run it
Open `index.html` in any browser.

## Limitations
This is a demo, not a safety product.
- Filtering uses fixed age tags on sample posts. There is no AI filter yet.
- The date of birth is self-entered and not verified.
- Passwords are stored unencrypted in the browser, and clearing browser data resets them and the time used.
- The limits are illustrative and have not been tested with parents or children.

## Next steps
Talk to parents, add a trusted age check, move passwords and limits to a server, and test an AI content filter.

## Author
Sanvi Bhasin

## Licence
MIT
