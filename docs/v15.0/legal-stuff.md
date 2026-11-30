# Legal Stuff

Information on licenses, personal integrity and more.

## License

Butler SOS is distributed under the [MIT license](https://en.wikipedia.org/wiki/MIT_License).

```
MIT License

Copyright (c) 2016-2026 Göran Sander

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Third-party notices

::: info Changed in 15.4.0
Up to and including Butler SOS 15.3.0, `THIRD-PARTY-NOTICES.md` listed a single package.
:::

Each Butler SOS release zip, for Windows, Linux and macOS, has a file named `THIRD-PARTY-NOTICES.md` beside the executable. The Docker image has the same file in `/nodeapp`.

### What was wrong before 15.4.0

Up to and including version 15.3.0, that file listed a single package. The Butler SOS executable, however, contains about 280 open-source packages that Butler SOS is built from. Most of their licences (MIT, ISC, BSD and Apache 2.0) ask that their copyright notice and licence text travel with every copy. The release zips did not carry them.

### What changed

`THIRD-PARTY-NOTICES.md` now lists every third-party package Butler SOS ships. Each entry gives:

- the package's name and version;
- its licence, for example `MIT` or `Apache-2.0`;
- where its source code is;
- the full licence text, exactly as the package itself ships it.

A few packages ship no licence file of their own. For those, the entry says which licence the package declares, and who its author is.

The file is rebuilt from the exact package versions in each release, and the release is checked against it, so it can't fall behind a dependency update.

### What to do

Nothing, in most cases. If your organisation reviews the licences of the software it runs, `THIRD-PARTY-NOTICES.md` in the release zip, or in the Docker image, is now the complete list to review.

## Data collection

This documentation site was built using [VitePress](https://vitepress.dev/) and consists of static web pages hosted on [GitHub Pages](https://pages.github.com/).

GitHub probably keep log files for GitHub Pages, your visit to this documentation site is thus likely to be recorded there. I do not have any access to those logs though.

## Web analytics

We use [Plausible Analytics](https://plausible.io/) to collect aggregated web analytics data.

Plausible Analytics is a privacy-friendly alternative to Google Analytics. No cookies are used and no personal data is collected.  
Web analytics data is stored on Plausible's servers in the EU.

## Telemetry data

For detailed information about Butler SOS' telemetry feature, what data is collected, and how it's used, please see the [telemetry documentation](/v15.0/about/telemetry).

If you at some future date decide that you want your Butler SOS telemetry data deleted from the database operated by Ptarmigan Labs, please follow this process:

1. Send your request by email to info -at- ptarmiganlabs -dot- com.
2. You must include the Butler SOS instance ID shown during Butler SOS startup. Without this ID Ptarmigan Labs cannot delete your telemetry data.
3. Ptarmigan Labs will confirm that your telemetry data has been deleted.
