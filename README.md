# Parallel Computing bilingual course site

Bilingual Jekyll course site for [tjluo-ucas.github.io/pc](https://tjluo-ucas.github.io/pc/), modeled on the UCAS Intelligent Software Engineering course site.

The public site presents the approved course scope, learning outcomes, 11-week theory sequence, eight laboratory stages, assessment evidence, reproducibility rules, and official cloud-resource guidance in Chinese and English.

## Local verification

```bash
ruby scripts/check_site.rb
ruby scripts/preview_build.rb
```

## Public-content boundary

- The site publishes course information and task specifications, not textbook solutions.
- Instructor solutions, hidden tests, student data, grades, and copyrighted PDFs remain outside this repository.
- Assessment weights not fixed by the source specification are explicitly marked for instructor approval.
- Cloud GPU/MPI availability and quotas are dynamic; students must inspect the assigned runtime.
