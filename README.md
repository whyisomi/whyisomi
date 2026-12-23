### InfoSec / Web / Games

Проекты по информационной безопасности, веб-разработке и играм. Инструменты защиты — на чистом Python (только стандартная библиотека), веб — TypeScript/JavaScript, игры — Godot 4.

**Сайт-портфолио:** https://whyisomi.github.io/

#### Информационная безопасность

| Репозиторий | Что делает |
|---|---|
| [network-security-lab](https://github.com/whyisomi/network-security-lab) | Сводный кейс: архитектура всех инструментов одним контуром защиты + сценарии экспериментов |
| [net-scanner](https://github.com/whyisomi/net-scanner) | Сетевой сканер безопасности: порты и баннеры, HTTP-заголовки, проверка TLS, отчёты JSON/HTML и оценка 0–100 |
| [secret-scanner](https://github.com/whyisomi/secret-scanner) | Поиск случайно закоммиченных ключей и токенов в коде и git-истории, маскировка секретов, exit-код для CI |
| [host-monitor](https://github.com/whyisomi/host-monitor) | Фоновый мониторинг хостов: порты, HTTP-статус, срок TLS-сертификата; алерты в лог и Telegram |
| [siem-lite](https://github.com/whyisomi/siem-lite) | Мини-SIEM: парсинг auth.log и nginx, детект брутфорса, спрея паролей и HTTP-сканирования, HTML-дашборд |
| [pass-meter](https://github.com/whyisomi/pass-meter) | Веб-проверка пароля (TypeScript): энтропия в браузере + сверка с HIBP по k-anonymity, GitHub Pages |
| [file-integrity](https://github.com/whyisomi/file-integrity) | Контроль целостности файлов по SHA-256: базовая линия, детект изменений, алерты в лог и Telegram |
| [honeypot](https://github.com/whyisomi/honeypot) | Фейковый HTTP/SSH-приёмник: сбор попыток входа и сканирования в JSONL-лог без паролей в открытом виде |
| [phishing-checker](https://github.com/whyisomi/phishing-checker) | Анализ URL на признаки фишинга: тайпосквоттинг, редиректы, TLS и сигналы страницы, риск-скор 0–100 |

#### Веб и приложения

| Репозиторий | Что делает |
|---|---|
| [ris-design](https://github.com/whyisomi/ris-design) | Сайт студии «РИС-Дизайн»: дизайн интерьеров, ремонт и отделка под ключ в Самаре |
| [lordfilm-app](https://github.com/whyisomi/lordfilm-app) | Android-клиент lordfilm: просмотр, скачивание и офлайн-просмотр |
| [-safekit](https://github.com/whyisomi/-safekit) | SafeKit — портфолио-приложение на React + TypeScript (данные только в localStorage браузера) |

#### Игры

- **KAGE** — неонуарный платформер про катану на Godot 4: кампания из 15 актов в 3 главах, 6 архетипов боссов, хаб, прокачка, синергии, AI-арт в едином стиле. В разработке; публичного репозитория пока нет.

#### Стек и интересы

Python · asyncio · sockets · SSL/TLS · HTTP · Git · HTML · JavaScript · TypeScript

Направления: SOC-аналитика, сетевая безопасность, DevSecOps, автоматизация проверок.
