# devops-ci-app

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Pull Request проходит проверки. Публикация выполняется после push в main.

- Health endpoint: /health
- Workflow: .github/workflows/ci.yml

Образ: ghcr.io/1firstness1/devops-ci-app
