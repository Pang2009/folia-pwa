# Folia on GitHub Pages

This repository builds the web app from the upstream [Folia source](https://github.com/chthollyphile/folia-major) and publishes it to GitHub Pages. Each push to `main` and each manual workflow run fetches the latest upstream `main`, builds it, and deploys the result.

After the first successful deployment, the site is available at:

`https://pang2009.github.io/folia-pwa/`

On Android, open the site in Chrome and choose **Add to Home screen** to use it as a PWA. This is a website installation, not an APK.

An installable Android build can be created from the official Folia web source using Capacitor and the **Build Folia Android APK** workflow in this repository. Releases include the debug-signed APK and a matching source archive; this is a community-built WebView package, not an official upstream Android release. See [ANDROID_BUILD.md](ANDROID_BUILD.md) for build instructions.

GitHub Pages only hosts static files. Folia features that require server-side APIs, backend services, or a separately configured music source may not work on this deployment. The upstream project documents Vercel and self-hosted options for a fuller web deployment.

Folia is licensed under AGPL-3.0; see the [upstream license](https://github.com/chthollyphile/folia-major/blob/main/LICENSE) and source repository.
