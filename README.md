# Countcraft

Find out how a lineup changes its swing decisions with two strikes and build thirty pregame features from pitch data.

[Open Countcraft](https://winterlabs.srv1165436.hstgr.cloud/countcraft/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/countcraft/watch.html) · [Read the project notes](projects/countcraft/README.md)

[![Countcraft film poster](projects/countcraft/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/countcraft/watch.html)

Built for [Baseball Feature Design Hackathon](https://www.kaggle.com/competitions/baseball-feature-design-hackathon). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/countcraft/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/countcraft/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py countcraft
```

To test the hosted app and film playback, run `python test/flows.py countcraft --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/countcraft/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/projects/countcraft/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/d9cdc9edbf57eab4fa375677bf8e625215526627/motion/countcraft) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/countcraft.mp4). The film’s SHA-256 digest is `17f9f86acde9d96e408990d03b7c3e13eb9be5962c5f112b060fd1498de430d0`.
