# genealogy-py (Python API client)

![status](https://img.shields.io/badge/status-early-orange)

Tips for tracing family photos online, and a tool for finding related pictures. This repo is a Python API client for family historians, with the face search widget on the page.

> Written for a real page, kept deliberately small.

## Setup

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from genealogy_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Good to know

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

Old photos match poorly; treat results as hints.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Async client
- Result export to CSV
- Typed response models

## See also

FaceOnLive runs a hosted face search at https://faceonlive.com/face-search-online/ if you want a ready-made service.

## License

MIT
