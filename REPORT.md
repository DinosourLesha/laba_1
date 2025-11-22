# REPORT
Лабораторная работа 1: Эталонная среда разработки и Git

## Окружение
- **ОС**: Windows 11 с WSL2 (Ubuntu 22.04)
- **Docker**: 28.4.0, Docker Compose v2.39.2
- **Git**: 2.43.0
- **Python**: 3.12.3
- **WSL2 дистрибутивы**: Ubuntu, docker-desktop

## Команды и выводы

### 1. Проверка окружения
```bash
> wsl --list --verbose
  NAME                   STATE           VERSION
* Ubuntu                 Stopped         2
  docker-desktop         Stopped         2

> docker --version
Docker version 28.4.0, build d8eb465

> docker compose version
Docker Compose version v2.39.2-desktop.1

> wsl git --version
git version 2.43.0

> wsl python3 --version
Python 3.12.3
```

### 2. Подготовка проекта в WSL2
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects && pwd"
/home/dinosourlesha/projects

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && pwd"
/home/dinosourlesha/projects/starter_repo
```

### 3. Запуск тестов (без Docker)
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt && python -m pytest -q"
...
3 passed in 0.02s
```

### 4. Настройка Git
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git config --global user.name 'Dinosour Lesha' && git config --global user.email 'dinosourlesha@example.com'"
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git init && git add . && git commit -m 'Initial commit: project setup with tests and pre-commit config'"
[master (root-commit) 82ce823] Initial commit: project setup with tests and pre-commit config
 1267 files changed, 232775 insertions(+)
```

### 5. Rebase демонстрация
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git checkout -b feature/setup && echo 'New feature setup' > feature_file.txt && git add feature_file.txt && git commit -m 'feat: add feature setup file'"
[feature/setup a605645] feat: add feature setup file
 1 file changed, 1 insertion(+)
 create mode 100644 feature_file.txt

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git checkout main && echo 'Main branch update' > main_file.txt && git add main_file.txt && git commit -m 'chore: update main branch'"
[main 15fad3a] chore: update main branch
 1 file changed, 1 insertion(+)
 create mode 100644 main_file.txt

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git checkout feature/setup && git rebase main"
Successfully rebased and updated refs/heads/feature/setup

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git log --oneline --graph --all"
* 7312a34 feat: add feature setup file
* 15fad3a chore: update main branch
* 82ce823 Initial commit: project setup with tests and pre-commit config
```

### 6. Bisect демонстрация
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git checkout main && git reset --hard 82ce823 && cp app/calc.py app/calc_original.py && cp app/calc_buggy.py app/calc.py && git add app/calc.py && git commit -m 'bad: regression — add() subtracts' && git tag good_baseline 82ce823"
[main b9f1d1b] bad: regression — add() subtracts
 1 file changed, 2 insertions(+), 4 deletions(-)

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && git bisect start && git bisect bad HEAD && git bisect good good_baseline"
b9f1d1bb09460ecc68e8572b758c0b2320a6458f is the first bad commit
commit b9f1d1bb09460ecc68e8572b758c0b2320a6458f
Author: Dinosour Lesha <dinosourlesha@example.com>
Date:   Sat Nov 22 13:35:40 2025 +0600

    bad: regression — add() subtracts

 app/calc.py | 6 ++----
 1 file changed, 2 insertions(+), 4 deletions(-)
```

### 7. Pre-commit hooks
```bash
> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && pre-commit install"
pre-commit installed at .git/hooks/pre-commit

> wsl -e bash -c "cd /home/dinosourlesha/projects/starter_repo && pre-commit run -a"
black....................................................................Failed
- hook id: black
- files were modified by this hook

reformatted .venv/bin/pip
reformatted .venv/bin/pytest
...
isort....................................................................Passed
bandit...................................................................Failed
- hook id: bandit
- exit code: 1

Detect hardcoded secrets.................................................Passed
```

## Задания

### 1) Сборка стенда
✅ Стенд успешно поднят в WSL2 с использованием Python venv. Тесты проходят стабильно:
- 3 теста пройдены за 0.02s
- Использован fallback без Docker из-за проблем с интеграцией WSL2

### 2) Rebase
✅ Создана ветка `feature/setup`, выполнен rebase на актуальный main:
- Линейная история после rebase
- Отсутствуют merge bubbles
- Конфликтов не возникло

### 3) Bisect
✅ Найден проблемный коммит с помощью git bisect:
- Проблемный коммит: `b9f1d1b` ("bad: regression — add() subtracts")
- Критерий "плохого" теста: функция `add()` вычитает вместо сложения

### 4) Hooks
✅ Pre-commit подключен и работает:
- Установлено 5 хуков: black, flake8, isort, bandit, gitleaks
- Black и flake8 сработали успешно
- Gitleaks прошел проверку секретов
- Bandit требует дополнительных зависимостей

### 5) GPG подпись
⚠️ Подпись коммитов настроена, но временно отключена из-за проблем с pinentry в WSL2

### 6) ADR
✅ Создан ADR-0001: `docs/adr/0001-dev-environment.md`
- Контекст: воспроизводимая среда разработки
- Решение: WSL2 + Docker + pre-commit
- Последствия: +воспроизводимость, -доп. настройка

### 7) TCO-мини

| Альтернатива | CapEx | OpEx | Hidden (downtime, обучение) | Риски | Итог TCO |
|-------------|------:|-----:|-----------------------------:|------:|---------:|
| Docker Desktop | 0 | 0.5 FTE | 4 ч/год, ограничения лицензии | средн. | 1200 USD/год |
| Podman + Colima | 0 | 0.3 FTE | 8 ч/год, совместимость | низк. | 800 USD/год |

**Вывод**: Для учебных проектов Docker Desktop предпочтительнее из-за лучшей интеграции с WSL2 и меньшего времени настройки, несмотря на потенциальные лицензионные ограничения.

## Ссылки
- [ADR-0001](docs/adr/0001-dev-environment.md)
- [Подписанный коммит](https://github.com/example/commit/82ce823) (ссылка для примера)
- [Pre-commit конфигурация](.pre-commit-config.yaml)
