<p align="center">
  <img src="../assets/logo.webp" alt="Логотип MarkText for Android" width="96" height="96">
</p>

<h1 align="center">MarkText for Android</h1>

<p align="center">
  <sub>
    🌐&nbsp;
    <a href="../../README.md">English</a>
    &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
    &nbsp;·&nbsp; <a href="README.zh-TW.md">繁體中文</a>
    &nbsp;·&nbsp; <a href="README.de.md">Deutsch</a>
    &nbsp;·&nbsp; <a href="README.es.md">Español</a>
    &nbsp;·&nbsp; <a href="README.fr.md">Français</a>
    &nbsp;·&nbsp; <a href="README.ja.md">日本語</a>
    &nbsp;·&nbsp; <a href="README.ko.md">한국어</a>
    &nbsp;·&nbsp; <a href="README.pt.md">Português</a>
    &nbsp;·&nbsp; <a href="README.tr.md">Türkçe</a>
    &nbsp;·&nbsp; <b>Русский</b>
  </sub>
</p>

<p align="center">
  <em>Markdown — тихо и по-вашему.</em>
</p>

<p align="center">
  <sub>Лёгкий Markdown-редактор для Android.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-4c566a?style=flat-square" alt="Лицензия: MIT">
  &nbsp;
  <img src="https://img.shields.io/badge/Android-7.0%2B-4c8492?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+">
  &nbsp;
  <a href="https://github.com/Renakoni/marktext-android/releases/latest"><img src="https://img.shields.io/github/v/release/Renakoni/marktext-android?style=flat-square&color=c98a4b&label=release" alt="Последний релиз"></a>
</p>

<p align="center">
  <a href="#возможности">Возможности</a> ·
  <a href="#сборка-из-исходников">Сборка из исходников</a> ·
  <a href="#лицензия-и-авторство">Лицензия</a>
</p>

<p align="center">
  <img src="../screenshots/editor-light.webp" alt="Редактирование Markdown-документа — светлая тема" width="240">
  &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
  <img src="../screenshots/editor-dark.webp" alt="Тот же документ в тёмной теме" width="240">
</p>

<p align="center">
  <sub>☀&nbsp; Светлая &nbsp;·&nbsp; Тёмная &nbsp;☾&nbsp; — как предпочитает ваша система</sub>
</p>

> [!NOTE]
> **Неофициальный порт сообщества** — не связан с командой MarkText, не одобрен
> и не поддерживается ею. Он основан на открытом ядре редактора MarkText (Muya)
> и изменяет его для Android; см. [Лицензия и авторство](#лицензия-и-авторство).

## Что это

MarkText for Android переносит на телефон редактирование Markdown с живым
предпросмотром из MarkText. Его редактор — Muya, открытое ядро MarkText, сильно
переработанное для мобильных устройств: быстрее на больших документах,
перекомпонованное под ширину телефона, с сенсорным выделением и панелями
инструментов. Всё, что вы пишете, отображается так же точно, как на компьютере,
а интерфейс рассчитан на управление одной рукой.

## Возможности

### Лёгкий Markdown-редактор, который не теряет ни слова

<table width="100%">
<tr>
<td valign="middle">

- Настоящее редактирование с живым предпросмотром (WYSIWYG).

- Полная поддержка CommonMark и GitHub Flavored Markdown: формулы (KaTeX),
  таблицы, сноски, front matter, диаграммы и код с подсветкой синтаксиса.

- Оглавление документа и поиск в редакторе, которые работают плавно даже в
  длинных файлах.

- Экспорт в **PDF** со встроенными формулами, подсветкой кода и шрифтами.

- **Не теряет вашу работу.** Автосохранение, черновики для восстановления и
  атомарная запись сохраняют каждое изменение.

- **Приватность по умолчанию.** Без аккаунта, без облака, без телеметрии — всё
  остаётся на устройстве.

- **Лёгкий.** Оболочка на Vue + Capacitor удерживает размер всего приложения
  около 7,8 МБ — компактно, но с полным набором функций.

</td>
<td width="220" valign="top"><img src="../screenshots/editor-rich.webp" alt="Таблицы, код и формулы отображаются на лету во время набора" width="200"></td>
</tr>
</table>

### Настройте под себя

<table width="100%">
<tr>
<td width="220" valign="middle"><img src="../screenshots/makeityours.webp" alt="Закреплённая панель форматирования и настроенная панель выделения (вставка) во время редактирования" width="200"></td>
<td valign="middle">

- **Собирайте свои панели инструментов.** Составьте нижнюю панель быстрых
  действий из набора команд и меняйте порядок перетаскиванием. Даже панель
  выделения может содержать ваши команды.

<br>

- **Темы и внешний вид.** Светлая, тёмная и более 30 пользовательских тем;
  настраиваемые шрифты и компоновка.

<br>

- **Markdown на ваш вкус.** Тонко настраивайте, как ваш Markdown записывается и
  отображается — от маркеров списков до front matter.

<br>

- **Контроль на уровне файла.** Кодировка, окончания строк и обработка
  завершающего перевода строки — для каждого документа отдельно.

</td>
</tr>
</table>

### Создано для телефона, удобно для всех

<table width="100%">
<tr>
<td width="220" valign="top"><img src="../screenshots/cjk.webp" alt="Редактор с китайским документом и китайским интерфейсом" width="200"></td>
<td valign="middle">

- **Ваши файлы остаются на месте.** Редактируйте `.md` прямо в любом
  хранилище через системный выбор файлов и передавайте документы в другие
  приложения и обратно через меню «Поделиться».

<br>

- **Для большого пальца.** Удобный охват одной рукой и спокойный интерфейс,
  в центре которого — редактор.

<br>

- **Доступность и сдержанность.** Спокойный графитовый дизайн, соответствующий
  WCAG 2.2 AA, с понятным порядком фокуса и минимальной, неброской анимацией.

<br>

- **Десять языков,** выбираются автоматически по языку системы: английский,
  немецкий, испанский, французский, японский, корейский, португальский,
  турецкий, а также китайский (упрощённый и традиционный).

</td>
</tr>
</table>

---

## Статус проекта

> [!IMPORTANT]
> Доступны подписанные публичные релизы. Каждый APK собирается рабочим процессом
> релиза репозитория, привязан к официальному сертификату выпуска и проходит
> проверки чистой установки и обновления с тем же ключом перед публикацией.

Подписанные сборки можно скачать на странице
[Releases](https://github.com/Renakoni/marktext-android/releases/latest).

## Сборка из исходников

Вам понадобятся [Node.js](https://nodejs.org/) с [pnpm](https://pnpm.io/) и
[Android Studio](https://developer.android.com/studio) (Android SDK и JDK;
приложение работает на API 24 и новее и собирается под API 36).

```sh
pnpm install          # установить зависимости
pnpm dev              # предпросмотр веб-оболочки в браузере
pnpm android:sync     # собрать веб-приложение и синхронизировать с проектом Android
pnpm android:open     # открыть в Android Studio и запустить на устройстве или эмуляторе
```

Остальные скрипты (`test`, `lint`, `typecheck`, `build`) описаны в `package.json`.
Мейнтейнерам релизов следует руководствоваться [`docs/RELEASING.md`](../RELEASING.md).

> [!TIP]
> Ядро Markdown-редактора — это встроенная **изменённая** копия `@muyajs/core`
> (Muya) в `third_party/muya`. Если вы её меняете, синхронизируйте правки с
> `node_modules/@muyajs/core/src/**` перед сборкой — контрактный тест ловит
> расхождения.

## Участие в разработке

Issues и pull request'ы приветствуются. Делайте каждое изменение узким по теме
и добавляйте тесты там, где это уместно.

## Лицензия и авторство

MarkText for Android распространяется по [лицензии MIT](../../LICENSE).

Это **неофициальный** порт, созданный на основе открытой работы MarkText и не
связанный с проектом MarkText и не одобренный им:

- **MarkText** — настольный редактор и дизайн, которому следует этот порт.
  Copyright © Luo Ran и участники MarkText, лицензия MIT.
- **Muya** (`@muyajs/core`) — ядро редактора, встроено и изменено в
  `third_party/muya` с сохранением исходной лицензии MIT
  ([`third_party/muya/LICENSE`](../../third_party/muya/LICENSE)).

## Благодарности

MarkText for Android опирается на огромный объём открытой работы:
редактор [MarkText](https://github.com/marktext/marktext) и его
[участников](https://github.com/marktext/marktext/graphs/contributors),
движок редактирования [Muya](https://github.com/marktext/muya), а также
[Vue](https://vuejs.org/), [Vite](https://vite.dev/) и
[Capacitor](https://capacitorjs.com/). Спасибо всем, кто их создал.

---

<p align="center"><sub><em>Markdown — тихо и по-вашему.</em></sub></p>
