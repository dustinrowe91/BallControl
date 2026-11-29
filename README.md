# BallControl

Camera-based ball-control drills that run in the browser. Each page tracks a colored ball through the phone's camera and counts reps. No video leaves the device.

| Page | Sport | Drills |
|---|---|---|
| `index.html` | Landing page | Pick a sport |
| `soccer.html` | Soccer | Toe taps, side-to-side, inside-outside, free count |
| `basketball.html` | Basketball | Pound it, crossover, target hunt, stay low |

## Running it

Browsers only allow camera access on secure pages, so serve this over https. Every push to `main` deploys the site with GitHub Pages through `.github/workflows/deploy-pages.yml`.

One-time setup: in the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.

For local testing, run `python3 -m http.server` and open `http://localhost:8000`. Localhost counts as secure.

## How tracking works

You tap the ball once to sample its color. Each frame is then scaled down to a 160-px image and filtered by hue, saturation and brightness. The largest connected blob is taken as the ball.

- **Soccer** counts a rep when the ball enters draggable target zones in the right order.
- **Basketball** counts a dribble when the ball's vertical motion turns from falling to rising.

Each page saves its own settings and personal bests in `localStorage`.
