# DesignCraft on iPad

This source package adds an installable Progressive Web App (PWA) setup to the existing
DesignCraft WebAssembly app. It does not convert the Rust/egui application into a native
Apple `.ipa`; it makes the existing browser build installable from Safari on iPadOS.

## Publish the app (no Mac required)

1. Create a GitHub repository and upload/push the contents of this project to its `main` branch.
2. In the repository, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**.
3. Open **Actions → Build and publish DesignCraft for iPad** and run the workflow (or push a change to `main`).
4. When the workflow succeeds, open the Pages URL shown in the workflow's deployment summary on the iPad using Safari.
5. In Safari, tap **Share → Add to Home Screen**. If shown, enable **Open as Web App**, then tap **Add**.
6. Launch the DesignCraft icon from the iPad Home Screen.

The first launch requires an internet connection to download the WebAssembly application. The
service worker caches same-origin resources for later launches, but offline availability of every
feature is not guaranteed. Browser file access, saving/exporting, and GPU support are subject to
iPadOS Safari capabilities.

## Native iPad app

A signed `.ipa` is a separate native packaging/signing task. It requires an Apple Developer
signing identity and provisioning profile, and a native iOS host target. This package does not
claim to include a built or signed `.ipa`.
