/opt/homebrew/Library/Homebrew/cmd/shellenv.sh: line 18: /bin/ps: Operation not permitted
# Asia Skills Passport Vision 2040

An interactive prototype app created for the **5th Japan–ASEAN–Taiwan Next Generation Exchange Forum**.

The prototype imagines a trusted, portable **Skill Pass** that helps people present verified skills and supporting evidence across borders, while helping employers compare candidates against role requirements.

## Demo

- [Skill Pass Demo](https://wanaincode.github.io/asia-skills-passport-vision2040/skill-pass-demo/)

## What the prototype demonstrates

- A job-seeker view for reviewing a Skill Pass, skill levels, and evidence documents.
- A hiring-manager view for comparing candidates against a job profile.
- QR-based sharing and candidate onboarding flows.
- Evidence previews for qualifications, language scores, employment records, and practical assessments.
- English as the default interface language, with a Japanese language switch in the header.

All people, records, documents, scores, and organisations shown in the app are fictional and are included solely to demonstrate the product concept.

## Run locally

This project is a static site with no build step.

```bash
git clone https://github.com/wanaincode/asia-skills-passport-vision2040.git
cd asia-skills-passport-vision2040
open skill-pass-demo/index.html
```

For a local HTTP server, you can also run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/skill-pass-demo/`.

## Project structure

```text
.
├── index.html                 # Skills Passport Vision 2040 landing page
└── skill-pass-demo/
    ├── index.html             # Interactive bilingual prototype app
    └── assets/                # Demo imagery
```

## Publishing

The repository is configured for GitHub Pages. Push changes to `main` to publish the static site through the included GitHub Actions workflow.
