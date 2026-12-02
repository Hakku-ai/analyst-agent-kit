# analyst-agent-kit

Шаблон рабочего репозитория аналитика для Codex: правила для агента, библиотека скиллов, кейсы и место для проектов. Каждый участник делает из шаблона свою закрытую копию и дальше работает только в ней.

## Своя копия

Нужен `gh`, вход в GitHub (`gh auth login`). В папке, где будет лежать репозиторий:

```
gh repo create analyst-agent-kit --private --template Hakku-ai/analyst-agent-kit --clone
cd analyst-agent-kit
gh auth setup-git
gh repo set-default <ваш логин>/analyst-agent-kit
```

Копия закрытая: её видите только вы и те, кого вы добавите. Связи с шаблоном у копии нет, pull request делается только в свой `main`.

## Скиллы в Codex

Скиллы лежат в `.agents/skills/`. Codex видит их в любой папке внутри репозитория без настройки.

Чтобы они были доступны и в других проектах, подключите репозиторий как маркетплейс плагинов и установите плагин:

```
codex plugin marketplace add <полный путь к папке analyst-agent-kit>
codex plugin add analyst-skills@analyst-agent-kit
```

Перезапустите Codex и наберите `$` в новом чате: в списке появятся скиллы с префиксом `analyst-skills:`. Плагин - копия скиллов на момент установки. После того как вы добавили или поменяли скилл, обновите его: `codex plugin remove analyst-skills@analyst-agent-kit`, затем снова `codex plugin add ...`.

Если команды `codex` нет, скопируйте папки из `.agents/skills/` в `~/.agents/skills/` (Windows: `%USERPROFILE%\.agents\skills\`).

## Что внутри

```
AGENTS.md                  правила для любого агента в репозитории
.agents/skills/            скиллы
  research-plan/           план исследования (plan.md)
  karpathy-llm-wiki/       вики по материалам: raw/ → wiki/, ответы, проверка
  proverka-chisel/         независимая проверка чисел и источников (check.md); образец скилла
  frontend-slides/         презентация одним HTML-файлом
  humanizer/               правка текста без штампов
  scientific-critical-thinking/  критический разбор выводов и доказательств
.agents/plugins/marketplace.json   маркетплейс для Codex
.codex-plugin/plugin.json          плагин analyst-skills
cases/                     кейсы по трекам и шаблон своей задачи
design/                    дизайн-система для презентаций
projects/                  ваши проекты, по папке на задачу
```

## Как начать свой проект

1. Ветка: `git checkout -b work-<имя>`.
2. Откройте репозиторий в Codex, выберите кейс в `cases/` или опишите свою задачу по `cases/_своя-задача.md`.
3. Попросите агента завести `projects/<имя>/` по `projects/README.md`: он расспросит вас по одному вопросу и напишет `AGENTS.md` проекта.
4. Откройте `projects/<имя>` как отдельный проект Codex и работайте там: план, материалы в `raw/`, вики, данные, результат, проверка.
5. Коммиты в `work-<имя>`, в конце - pull request в `main` своей копии.

## Источники скиллов

| Скилл | Откуда | Лицензия | Что изменено |
|---|---|---|---|
| research-plan | написан для интенсива | MIT (этот репозиторий) | - |
| proverka-chisel | написан для интенсива | MIT (этот репозиторий) | - |
| karpathy-llm-wiki | [Astro-Han/karpathy-llm-wiki](https://github.com/Astro-Han/karpathy-llm-wiki), коммит `eafcc77` | MIT, Yuhan Lei | переведён и переложен на раскладку `projects/<имя>/raw → wiki`, заголовок raw-файлов (url, date, publisher, level), русские шаблоны; скрипт `check_evidence.py` без изменений |
| frontend-slides | [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides), коммит `9906a34` | MIT, Zara Zhang | SKILL.md переписан: дизайн-система проекта, деловой стиль, без публикации в интернет и набора bold-шаблонов; CSS, шаблон HTML, анимации, пресеты и скрипты экспорта - без изменений |
| humanizer | [blader/humanizer](https://github.com/blader/humanizer), коммит `a32f244` | MIT, Siqi Chen | добавлен раздел «Русский текст» с примерами штампов, описание на русском |
| scientific-critical-thinking | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills), `skills/scientific-critical-thinking`, коммит `4c84072` | MIT, K-Dense Inc. | добавлен раздел «В этом репозитории» |

Файлы лицензий лежат в папках скиллов.

## Лицензия

MIT, см. `LICENSE`. На скиллы из других репозиториев действуют их лицензии.
