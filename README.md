# Tap Counter Studio website

This is the GitHub Pages-ready website package for Tap Counter Studio v14.

## Publish it with GitHub Pages

1. Create a new GitHub repository. A repository named `tap-counter-studio` is fine.
2. Upload **all the contents of this folder** to the repository's `main` branch. Keep the `.github/workflows/pages.yml` file and its folders; do not upload only `index.html`.
3. In the repository, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**.
4. Open the **Actions** tab. Wait for **Deploy Tap Counter Studio** to finish successfully.
5. Open the Pages URL shown in the deployment. Use that website on Android Chrome.

The workflow installs the exact `@ffmpeg/ffmpeg` version used by the app and copies its ESM worker modules onto the same website origin. The app then loads its worker from `./ffmpeg/worker.js`, avoiding the cross-origin Worker error from the CDN import.

## Notes

- The first offline rebuild still downloads the FFmpeg core JavaScript and WebAssembly files from jsDelivr. The user's video is processed in the browser; it is not uploaded by this app.
- Keep the page open while an export is running.
- This package fixes the worker-origin configuration. It has not been end-to-end tested on your specific Android device or with your videos.
