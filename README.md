# Gurseet Singh

Indie founder (5+ years building SEO-driven web platforms), open-source privacy maintainer, and BSc in Industrial Engineering and Management student at **LUT University** in Finland (based in Helsinki).

### Flagship Open-Source Ecosystem: [DOMScrub](https://github.com/gurseetsinghahuja/domscrub) ([domscrub.tech](https://domscrub.tech))

**DOMScrub** is an MIT-licensed, zero-dependency, 100% offline privacy and PII redaction suite built so developers, QA engineers, students, and everyday citizens can scrub National IDs, IBANs, payment cards, session cookies, EXIF GPS coordinates, and cloud API tokens locally before sharing screenshots, `.har` captures, or photos with AI chats and public issue trackers.

| Surface | Package / Install | Core Engineering |
| :--- | :--- | :--- |
| **SDK, CLI & Playwright** | `npm i domscrub` | `< 5 ms` pre-raster Light + Shadow DOM coordinate scanner (`Range.getClientRects()`), mathematical check-digit validators (MOD-97 IBAN, Luhn, Finnish HETU MOD-31, Indian Aadhaar Verhoeff D5, German Steuer-ID ISO 7064, Swedish Personnummer, US SSN, cloud tokens), deep `.har` scrubber, lossless binary EXIF GPS stripper, and Playwright `safeScreenshot()`. |
| **Smart PDF 1.4 Engine** | `npm i smart-canvas-pdf` | Zero-dependency binary PDF 1.4 generator with pixel-row luminance variance whitespace pagination so multi-page screenshots never slice lines of text across A4 or Letter page breaks. |
| **CI / PR Leak Guard** | `uses: gurseetsinghahuja/domscrub@v1` | Node 20 GitHub Action scanning pull requests for unsanitized `.har` logs, embedded JPEG/PNG EXIF GPS (`0x8825`) metadata, and exposed secrets. |
| **MV3 Extension & Web Studio** | [domscrub.tech](https://domscrub.tech) | Strict `connect-src 'none'` offline full-page capture, Auto-PII redaction studio, and smart PDF exporter working natively across Google Chrome, Pure Chromium, Ungoogled-Chromium, Brave, Edge, and Firefox. |

### Contributing Country Checksum Validators

We welcome external contributors adding pure-math national identifier check-digit validators under [`packages/domscrub/src/validators/`](https://github.com/gurseetsinghahuja/domscrub/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).

### Links

* **Project & Live Offline Tools:** [https://domscrub.tech](https://domscrub.tech)
* **LinkedIn:** [linkedin.com/in/gurseet-singh](https://www.linkedin.com/in/gurseet-singh/)
* **X:** [x.com/SinghGurseets](https://x.com/SinghGurseets)
* **Quora:** [quora.com/profile/Gurseet-Singh-4](https://www.quora.com/profile/Gurseet-Singh-4)
* **Security & Maintainer Contact:** `gurseet@domscrub.tech` / `security@domscrub.tech`
