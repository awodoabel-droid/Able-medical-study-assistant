# Able-medical-study-assistant
An automated medical education assistant designed to support daily medical studies.

Features

- Daily medical anatomy topics.
- Detailed anatomical relations.
- Important clinical correlations.
- Active-recall multiple-choice questions.
- Daily revision materials.

Goal

To make medical learning easier through consistent study, clinical understanding and active recall.

## Daily study automation

The GitHub Actions workflow runs daily at 08:00 UTC and can also be started manually from the **Actions** tab. Each run generates an anatomy lesson with structural relations, clinical correlations, and 20 multiple-choice questions, saves it as `study-material/YYYY-MM-DD.md`, commits it to the default branch, and opens an issue linking to the lesson.

Before the first run, add an `OPENAI_API_KEY` repository secret under **Settings → Secrets and variables → Actions**. The workflow uses the OpenAI API; API usage may incur charges. It also requires Actions to be enabled for the repository. Generation stops with an error if the secret is missing or the generated lesson does not contain exactly 20 numbered questions.

Status

Daily generation is configured; the first run requires the `OPENAI_API_KEY` secret.
