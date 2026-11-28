# Calm Wife (AppADay Day 205)

Calm Wife helps a nervous driver understand a dashboard warning light in plain language. She taps the symbol she sees, or types a trouble code from a scan tool, and gets a clear verdict, what to do in the next five minutes, a cost range, and a short script to read to the mechanic. Category: Productivity and Life (P).

Live at https://augustineiacopelli.github.io/appaday-205-calm-wife/

## How it works

The home screen shows all 25 warning symbols grouped by color (7 red, 11 amber, 5 green, 2 blue), so one tap on a symbol is the shortest path to an answer. Four optional color chips filter the grid. A car field (year, make and model) is saved on the device in localStorage and is dropped into the mechanic script so it reads naturally.

A result card leads with a verdict banner. Keep driving is soft green with a circle, Get it checked this week is amber with a triangle, and Pull over now is coral red with an octagon, so color is never the only signal. Below it are what the light means, the next five minutes, a cost range, and the mechanic script with a Copy button. The Check engine card has an Is the light flashing switch that upgrades the verdict to Pull over now and swaps in the matching advice.

The code box accepts one letter plus four digits, ignores case and spaces, and covers 30 common codes (P0420, P0171, P0300 through P0304, the fuel vapor codes, sensor codes and a few transmission codes). A malformed entry shows a gentle format hint. A well formed code that is not in the list shows a neutral card with no verdict that says most auto parts stores read codes for free and to give the mechanic the code.

The footer reminds her that this is general guidance only, and that a red light always means stop safely and call for help.

## Files

index.html is the whole app: HTML, CSS and vanilla JavaScript with no network or API dependency. All content lives in one DATA object at the top of the script, with SYMBOLS (an array of 25) and CODES (an object keyed by code). P0301 through P0304 are generated from one template with the cylinder number substituted. To add a symbol or code, add one entry with name, color, verdict (go, week or stop), why, now, cost and script, using the {car} placeholder in the script.

## Notes

This is not an AI app, so it carries no models.js or keys.js tags. The head holds the viewport meta, the five home screen icon tags and the two Save to Phone tags for app 205, with the home screen name set to Calm Wife. No Web Bluetooth. Touch targets are at least 44px, type uses clamp(), and the layout was checked at 375px.
