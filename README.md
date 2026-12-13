# Playwright Docker Images

multi-arch x multi-browser

View on Docker Hub: [https://hub.docker.com/r/jacoblincool/playwright/](https://hub.docker.com/r/jacoblincool/playwright/)

## Tags

- `jacoblincool/playwright:base` - Ubuntu Noble, Node 24, Playwright
- `jacoblincool/playwright:chromium` - Ubuntu Noble, Node 24, Playwright, Chromium
- `jacoblincool/playwright:firefox` - Ubuntu Noble, Node 24, Playwright, Firefox
- `jacoblincool/playwright:webkit` - Ubuntu Noble, Node 24, Playwright, WebKit
- `jacoblincool/playwright:chrome` - Ubuntu Noble, Node 24, Playwright, Chrome
- `jacoblincool/playwright:msedge` - Ubuntu Noble, Node 24, Playwright, Edge
- `jacoblincool/playwright:all` - Ubuntu Noble, Node 24, Playwright, All Browsers

### Lightweight Images

- `jacoblincool/playwright:base-light` - Alpine 3.23, Node 24, Playwright
- `jacoblincool/playwright:chromium-light` - Alpine 3.23, Node 24, Playwright, Chromium

### Playwright Servers

Those images are running Playwright Server and expose the WebSocket endpoint, see [./server](./server) for more details.

- `jacoblincool/playwright:chromium-server`
- `jacoblincool/playwright:firefox-server`
- `jacoblincool/playwright:webkit-server`
- `jacoblincool/playwright:chrome-server`
- `jacoblincool/playwright:msedge-server`
- `jacoblincool/playwright:chromium-light-server`

The default endpoint is `ws://localhost:53333/playwright`, you can override it by setting the `BROWSER_PORT` and `BROWSER_WS_ENDPOINT` environment variables.

They can be run using the following command:

```sh
docker run --rm -p 53333:53333 jacoblincool/playwright:chromium-light-server
```

#### Connect to server using Playwright

##### Javascript

```javascript
import { chromium } from "playwright";
const browser = await chromium.connect("ws://localhost:53333/playwright");
```

##### Python

Use the same Playwright major and minor version in the Python client and the server image.

```python
import asyncio
from playwright.async_api import async_playwright


async def main():
    async with async_playwright() as playwright:
        browser = await playwright.chromium.connect("ws://localhost:53333/playwright")
        page = await browser.new_page()
        await page.set_content("<title>Playwright server connected</title>")
        print(await page.title())
        await browser.close()


asyncio.run(main())
```

#### Connect to an existing Chrome over CDP

For a browser-level CDP URL from a local Chrome instance or a [hosted Chrome desktop](https://cloudbrowser.tv/virtual-browser),
attach with `chromium.connect_over_cdp()`. Set `CDP_URL` to the full WebSocket URL, including its path and query string.

```python
import asyncio
import os
from playwright.async_api import async_playwright


async def main():
    async with async_playwright() as playwright:
        browser = await playwright.chromium.connect_over_cdp(os.environ["CDP_URL"])
        page = await browser.contexts[0].new_page()
        await page.set_content("<title>Chrome CDP connected</title>")
        print(await page.title())
        await page.close()
        await browser.close()


asyncio.run(main())
```

## Supported Architectures

| Browser  | ARMv8 (`aarch64`) | AMD64 (`x86_64`) |
| -------- | :---------------: | :--------------: |
| Chromium |         ✅         |        ✅         |
| Firefox  |         ✅         |        ✅         |
| WebKit   |         ✅         |        ✅         |
| Chrome   |         ❌         |        ✅         |
| Edge     |         ❌         |        ✅         |

### Lightweight Image Architectures

| Browser  | ARMv8 (`aarch64`) | AMD64 (`x86_64`) |
| -------- | :---------------: | :--------------: |
| Chromium |         ✅         |        ✅         |

## Sources

GitHub: <https://github.com/JacobLinCool/playwright-docker>
