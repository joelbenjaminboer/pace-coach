# Pace Coach

A small web app that talks you through interval and tempo runs: it reads GPS pace and says
"speed up" or "ease off" when you drift out of the target range, announces each rep, and
summarises the session at the end.

- Open a workout with a link: `#w=<base64url JSON>` or `#<workout-id>@<vdot>@<marathon-pace-sec>`.
- Or build quick intervals on the start screen.
- Works best in Chrome on Android with the screen on (it keeps the screen awake).
- Add `?simfast` to the URL to test with simulated GPS.

No accounts, no tracking. Nothing you run is sent anywhere: the workout travels in the URL
fragment, which browsers never send to the server.
