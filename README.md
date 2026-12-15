# Практическая работа №11: Полный цикл CI/CD (GitHub Actions, Docker Hub, ArgoCD)

[![LINT-TEST-BUILD-CHECK](https://github.com/artur33arty/devops-lab11-cicd/actions/workflows/cicd.yml/badge.svg)](https://github.com/artur33arty/devops-lab11-cicd/actions/workflows/cicd.yml)

## Выполнил: Абубакиров Артур

### Цель работы
Построить сквозной автоматизированный конвейер **CI/CD** в парадигме **GitOps**: от коммита разработчика в ветку `dev` до автоматического тестирования в GitHub Actions, публикации образа в Docker Hub и автодеплоя новой версии приложения в кластер Kubernetes (Minikube) через **ArgoCD**.

---

### Структура проекта
- `server/` — веб-сервер на Python (`application.py`), модульные тесты (`test_application.py`), `index.html` (версия 2) и `dockerfile`.
- `server-k8s-manifests/` — Kubernetes-манифест `devops-psu.yml` (`Deployment` + `Service` типа `LoadBalancer`).
- `.github/workflows/` — сценарии CI/CD: `devops_course_pipeline.yml`, `cicd.yml` и `release.yml`.
- `requirements.txt` — зависимости для этапа тестирования (`pylint`, `pytest`).
- `screenshots/` — скриншоты всех этапов настройки и сквозного тестирования.

---

### Шаг 1. Подготовка проекта, ветвление и защита ветки `master`
- Создан публичный репозиторий `devops-lab11-cicd` на GitHub.
- Написаны исходный код сервера `server/application.py`, юнит-тесты `server/test_application.py` и `server/dockerfile`.
- Разработка вынесена в ветку `dev`, а в настройках GitHub (*Rulesets*) активировано правило `master-protect`, запрещающее прямые коммиты и удаление ветки `master` без Pull Request.

![Инициализация репозитория и ветки dev](screenshots/repo_init_and_dev_branch.png)
![Настройка защиты ветки master](screenshots/master_branch_protection.png)

---

### Шаг 2. Настройка CI-пайплайна (GitHub Actions) и отладка
- Добавлены воркфлоу `devops_course_pipeline.yml` и боевой `cicd.yml` (`LINT-TEST-BUILD-CHECK`), запускающийся на ветке `dev`:
  1. **lint** (`pylint`): статический анализ Python-кода.
  2. **unit-tests** (`pytest`): проверка модульных тестов.
  3. **build-test**: сборка Docker-образа, запуск контейнера и проверка ответа через `curl`.
- Продемонстрирован перехват ошибок при первом запуске: `pytest` зафиксировал неверный возврат `take_five()`, а `pylint` выдал замечания `C0114, C0115, C0116`.
- Код исправлен (`return 5`), правила линтера настроены флагом `-d C0114,C0115,C0116`, после чего все этапы CI прошли успешно, и изменения влиты через Pull Request в `master`.

![Перехват ошибок линтером и тестами в CI](screenshots/ci_failed_debug.png)
![Успешное прохождение всех этапов CI](screenshots/ci_all_passed.png)
![Проверки в Pull Request перед слиянием](screenshots/pr_checks_passed.png)

---

### Шаг 3. Куберизация приложения, Docker Hub и CD-пайплайн (`release.yml`)
- В Docker Hub создан публичный репозиторий `devops-psu` и выпущен персональный токен доступа, добавленный в *GitHub Actions Secrets* (`DOCKER_USERNAME`, `DOCKER_TOKEN`).
- Создан манифест `server-k8s-manifests/devops-psu.yml` (`Deployment` + `Service` LoadBalancer на порт `12345`, `imagePullPolicy: Always`).
- Разработан CD-сценарий `.github/workflows/release.yml`, который при слиянии в `master` собирает и пушит образ в Docker Hub, подставляет метку `release-date` в манифест и отправляет его в ветку `release`.

![Настройка секретов Docker Hub в GitHub](screenshots/dockerhub_and_secrets.png)
![Манифест devops-psu.yml](screenshots/k8s_manifest_code.png)
![Успешное выполнение CD-пайплайна release.yml](screenshots/cd_release_pipeline.png)
![Опубликованный образ в Docker Hub](screenshots/dockerhub_image_pushed.png)

---

### Шаг 4. Установка ArgoCD и сквозная проверка GitOps (`version 2`)
- В пространстве имен `argocd` развернут контроллер **ArgoCD**, сервис `argocd-server` опубликован наружу через `LoadBalancer` и проброс порта `55055 -> 443` в VirtualBox.
- Репозиторий GitHub подключен к ArgoCD по SSH с помощью приватного ключа (`Status: Successful`).
- Создано приложение `devops-psu`, отслеживающее ветку `release` (`Auto-Sync`, `Self-Heal`, `Auto-Create Namespace`).
- Проведен сквозной тест: добавлен файл `server/index.html` с текстом **`Hello! I'm version 2`**, изменения отправлены в `dev`, прошли все этапы CI, влиты через Pull Request в `master`, пересобраны CD-пайплайном и автоматически задеплоены ArgoCD в кластер Kubernetes.

![Запуск ArgoCD и вход в веб-интерфейс](screenshots/argocd_pods_and_login.png)
![Подключение репозитория GitHub к ArgoCD по SSH](screenshots/argocd_repo_connected.png)
![Первичная синхронизация приложения в ArgoCD](screenshots/argocd_app_synced.png)
![Автосинхронизация версии 2 в ArgoCD и проверка в браузере](screenshots/argocd_v2_autosync_browser.png)
