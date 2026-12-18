# GitHub және commit: қадамдық нұсқау (екі адамға)

**Commit дегеніміз не?** Файлдағы өзгерістің «сақталған нұсқасы» және оған жазылған қысқа сипаттама. Оқытушы GitHub-та кім қандай commit жасағанын көреді, сондықтан әрқайсыңыздың аккаунтыңыздан **нақты өз жұмысыңыз** commit болуы керек (жеке бағаның 10 балы).

## 0. Алдын ала
- Екеуіңіздің де github.com-да аккаунтыңыз болсын (тегін).
- Репозиторийдегі commit-тер **GitHub аккаунтыңыздың атымен** көрінеді, сондықтан өз аккаунтыңыздан жасаңыз.

## 1. Репозиторий жасау (Тоғжан)
1. github.com → оң жақ жоғарыдағы **+** → **New repository**.
2. Аты: `credit-risk-ml-project`. **Public** таңдаңыз. «Add a README» белгісін **қоспаңыз**. **Create repository**.
3. **Settings → Collaborators → Add people** → Саминаның GitHub аты → оған шақыру жіберіледі.
4. Самина поштасындағы/GitHub-тағы шақыруды **Accept** етеді.

## 2. Файлдарды жүктеу (браузер арқылы, командасыз)
Репозиторий құрылымы:
```
credit-risk-ml-project/
├── README.md
├── DEFENSE.md            (қаласаңыз, қоспауға болады)
├── credit_risk_project.ipynb
├── presentation.ipynb
├── data/credit_risk_dataset.csv
└── figures/*.png
```
**Тоғжан** (өз аккаунтынан): репозиторий бетінде **uploading an existing file** → `data/` және `credit_risk_project.ipynb` файлдарын сүйреп апарыңыз. Төменгі **Commit message** жолына: `Add dataset and main notebook (EDA, preprocessing)` → **Commit changes**.
Папка (`data/`, `figures/`) жасау үшін: **Add file → Create new file** → атау жолына `data/` деп жазсаңыз папка шығады; не болмаса бүкіл папканы сүйреп апарыңыз.

**Самина** (өз аккаунтынан, браузерде өз логинімен кіріп): **Add file → Upload files** → `presentation.ipynb`, `figures/` папкасы, `README.md`. Message: `Add presentation and README`.

## 3. Өз бөліміңізді шынымен өңдеп commit жасау
Commit тарихы қарапайым жүктеуден көрі нақты жұмысты көрсетуі керек. Ұсыныс:
- **Тоғжан:** README-дегі «Деректер» және «Алдын ала өңдеу» бөлімдерін **өз сөзімен** қайта жазып (файлдағы қарындаш белгісі ✏️ → өзгерту → **Commit changes**), message: `README: describe data and preprocessing`. Ноутбукті Colab-та іске қосып, қателер болса түзетіп, `Fix: ...` деп commit жасаңыз.
- **Самина:** README-дегі «Модельдерді салыстыру», «Регуляризация», «Қорытындылар» бөлімдерін өз сөзімен тексеріп, `README: update model comparison section`, `Add speaker notes to presentation` сияқты commit-тер.
- Бір commit-те бәрін емес, **3–6 кіші commit** жасаған дұрыс.

## 4. Colab-та іске қосу (екеуіңіз де тексеріңіз)
1. colab.research.google.com → **File → Open notebook → GitHub** → репозиторий сілтемесін қойып, `credit_risk_project.ipynb` таңдаңыз.
2. Сол жақтағы 📁 → `data/` папкасына `credit_risk_dataset.csv` жүктеңіз (ноутбук файл таппаса, өзі жүктеуді сұрайды).
3. **Runtime → Run all**. Шамамен 10–15 минут. Қатесіз толық өтуі керек.
4. Презентация үшін `presentation.ipynb` ашып, `figures/` папкасын жүктеңіз (суреттер ноутбуктің ішінде сақталған, сондықтан жүктемесеңіз де көрінеді).

## 5. Қолмен (терминалмен) істегіңіз келсе
```
git clone https://github.com/<аккаунт>/credit-risk-ml-project.git
cd credit-risk-ml-project
# файлдарды осы папкаға көшіріңіз
git add .
git commit -m "Add dataset and main notebook"
git push
```
Бірінші рет `git config --global user.name "Аты"` және `git config --global user.email "email@..."` қажет болуы мүмкін.

## 6. Тапсырар алдында чек-лист
- [ ] Екеуіңіздің де commit-теріңіз бар (Insights → Contributors бетінен көруге болады)
- [ ] README-дегі аттар мен рөлдер дұрыс
- [ ] Ноутбук Colab-та басынан аяғына қатесіз өтті
- [ ] Лицензияны Kaggle бетінен тексердіңіз
- [ ] Датасет басқа топта қайталанбайтыны расталды
- [ ] Екеуіңіз де барлық бөлімді түсіндіре аласыз (DEFENSE.md)
