# IZZI CRM — готовый пакет с настройками Firebase

Конфигурация вашего проекта `izzi-crm` уже подставлена в `firebase-config.js` (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`, `measurementId`).

## Что осталось сделать в Firebase Console (1–2 минуты)
1. **Authentication → Sign-in method**: убедитесь, что включён **Email/Password** и нажато **Save**.
2. **Authentication → Users**: нажмите **Add user** и создайте аккаунт (e-mail и пароль) для себя и сотрудников.
3. **Firestore Database**: создайте базу данных (если ещё не создана).
4. **Firestore Database → Rules**: вставьте содержимое файла `firestore.rules` из этого пакета и нажмите **Publish**, чтобы закрыть базу от посторонних и разрешить работу только авторизованным сотрудникам.

## Публикация на GitHub Pages
1. Создайте репозиторий на GitHub (например, `izzi-crm`).
2. Загрузите все файлы из этого пакета в корень репозитория:
   - `index.html`
   - `firebase-config.js`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `firestore.rules` (для справки, в браузер не грузится)
3. В репозитории откройте **Settings → Pages**, в разделе **Build and deployment → Branch** выберите ветку `main` и папку `/ (root)`, затем нажмите **Save**.
4. Когда появится ссылка `https://<ваш-логин>.github.io/izzi-crm/`, откройте её в Chrome на телефоне Xiaomi, войдите под своим e-mail и паролем и нажмите в меню Chrome **«Добавить на главный экран»** (или **«Установить приложение»**).
