# Pixel Wellness

A retro, pixel-art web app that turns healthy habits into a game, helping students cut down on screen time.

**1st Runner-Up, App/Web Dev category, GIIS Next Gen Hackathon.** Built as a team project.

**Demo:** https://giis-hackathon-2025-main.vercel.app

## Features

- Five timed wellness activities: reading, meditation, walking, drinking water and deep breathing
- A study timer that awards points
- Ten avatars: three available from the start and seven unlocked with points
- Screen-time and most-used-app inputs
- Affirmations and an animated cat companion

## Tech stack

Python, Flask, Jinja2, JavaScript, Bootstrap 5 and custom CSS. Hosted on Vercel.

## Run it locally

```bash
pip install -r requirements.txt
python main.py
```

Then open http://localhost:5000. Session cookies are set to HTTPS-only for the hosted version, so if your browser doesn't keep you signed in locally, set `SESSION_COOKIE_SECURE` to `False` in `app.py` while developing.

Run the tests with `python -m unittest test_app`.

## Limitations

Progress is stored in the browser session, not a database, so it doesn't carry over between devices.
