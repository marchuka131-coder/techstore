# TechStore → APK

## Спосіб 1 (без встановлення нічого): GitHub Actions
1. Створіть репозиторій на github.com і завантажте туди ВСЕ з цієї папки (разом з папкою .github).
2. Відкрийте вкладку Actions → "Build APK" → Run workflow.
3. Через ~3–5 хв у результаті запуску завантажте артефакт TechStore-apk → app-debug.apk.
4. Перекиньте на телефон і встановіть (дозвольте "встановлення з невідомих джерел").

## Спосіб 2: локально (потрібні Node 18+, JDK 17, Android Studio)
npm install
npx cap add android
npx cap sync android
npx cap open android   # Build → Build APK(s)

## Примітка
Сайт підтягує Tailwind та шрифт Inter з інтернету, тож додатку потрібне підключення до мережі.
