# 1. Перейти в папку проєкту та створити файли
mkdir pr3-audio-release && cd pr3-audio-release
# (створіть index.html та styles.css з кодом вище)

# 2. Запустити локальний сервер (оберіть один варіант)
python3 -m http.server 5500
# або, якщо є Node.js:
npx serve .

# 3. Ініціалізувати Git та відправити на публічний репозиторій
git init
git add .
git commit -m "PR3: CSS Grid audio release page"
git branch -M main
git remote add origin https://github.com/<ВАШ_НІК>/pr3-audio-release.git
git push -u origin main