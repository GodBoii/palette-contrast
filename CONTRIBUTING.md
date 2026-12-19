# Contribute to Inkpair

We welcome reproducible color cases, keyboard navigation improvements and ways to bring existing palettes into the checker. Include the two colors and the intended text size.

1. Check [issues](https://github.com/Santosh0607/palette-contrast/issues) and [open pull requests](https://github.com/Santosh0607/palette-contrast/pulls) for related work. If you want to work on an issue, a short note on your approach helps others avoid duplicate effort.
2. Fork the repository, create a branch from main and open `index.html` in a browser. No build step is required.
3. Keep the patch focused on one user problem. Keep unrounded ratios for pass/fail checks. Test near-threshold pairs and impossible targets. Verify that a control remains reachable with the keyboard.
4. For logic changes, include a regression case in `contrast.test.js`. With Node.js 22 or newer, run `node --test contrast.test.js`. For interface changes, check a narrow screen, desktop and keyboard navigation. The optional Chrome check is `node scripts/browser-check.js`.
5. In the pull request, link any related issue, describe the change and report tests, including anything you could not run. A small example is often more useful than a long description.

Please keep the app usable offline and avoid adding tracking or unnecessary dependencies. Use fictional data in reports. If you find a security concern, use GitHub's private reporting option where available, or request a private channel without posting sensitive details.
