# keep the consol

Chrome Manifest V3 extension for saving a JavaScript snippet, running it in the current page, and optionally running it after pages load.

## Install in Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Choose **Load unpacked** and select this project folder.
4. Pin **keep the consol** from the Extensions menu.

Open the extension icon, enter JavaScript, then choose **지금 실행**. The code is saved automatically when you run it. **코드 저장** saves it without running. Enable **사이트 이동 시 자동 실행** to run the saved snippet after each HTTP or HTTPS page finishes loading.

Enable **모든 사이트에서 CSP 제거** only when needed. It removes the `Content-Security-Policy` response header from top-level HTTP and HTTPS pages, which weakens the security protections those sites set. Reload already-open pages after changing this setting. Meta-tag CSP policies are not removed.

The extension needs access to websites to execute code there. Chrome blocks extensions from injecting into internal browser pages such as `chrome://extensions` and the Chrome Web Store.
