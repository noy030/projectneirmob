# Project Reboot: אתר האירוע

אתר הלארפ Project Reboot בהשראת NieR:Automata. עברית, RTL, מיועד קודם כל לטלפון.
HTML/CSS/JS טהור, בלי build ובלי תלויות. כל קובץ HTML מכיל את ה-CSS וה-JS של עצמו.

- אתר חי: https://noy030.github.io/projectneirmob/ (GitHub Pages, ענף `main`)
- **push ל-`main` = פרסום לשחקנים.** לפני push: להראות לנוי מה השתנה ולחכות לאישור.
- הריפו ציבורי, כולל הקובץ הזה. לא לשמור בו סיסמאות, מפתחות או ספוילרים של המשחק.

## מה יש איפה

| קובץ | תוכן |
|---|---|
| `index.html` | דף הבית. רוב התוכן באובייקט `C` (לחפש `var C = {`): about, factions, rules, gallery, groups, team, faq, join |
| `mechanics.html` | חוקי המשחק. HTML רגיל, סעיפים לפי id: `gear` `combat` `hp` `respawn` `models` `loadout` `abilities` `phones` `resources` `engineering` `hack` |
| `archive-data.js` | תוכן ארכיון הלור: `TIMELINE` ו-`ARCHIVE`. הוראות ותבניות בראש הקובץ |
| `archive.html` | התצוגה של הארכיון. לא נוגעים בו כדי להוסיף תוכן |
| `quiz.html` | שאלון "אנדרואיד או מכונה?" |

תמונות יושבות בשורש: `group_*` קבוצות, `image_*` צוות, `arc_*` ארכיון, `mech_*` מכאניקה.
משחקי Hack The Box נמצאים בריפו נפרד: `noy030/hack`.

הקבצים גדולים. לחפש עם grep את הסעיף הרלוונטי ולקרוא רק אותו, לא את כל `index.html`.

## חוקים שאסור לשבור

1. **ES5 בלבד.** האתר רץ גם ב-WebView ישנים באנדרואיד. בלי `let`/`const`, arrow functions, template literals, `?.`, `??`, spread, `padStart`, `closest` או `forEach` על NodeList. ב-`index.html` יש תחליפים: `each`, `mapJoin`, `padN`, `closestEl`, `safePlay`.
2. **מספרי ARC נספרים מסוף הרשימה.** פריט חדש נכנס תמיד בראש `ARCHIVE`. לא מוחקים פריט ולא משנים סדר, כי זה שובר קישורים. להסתרה: `hidden:true`, ולמיזוג גם `merged:"ARC-0XX"`.
3. **אחרי כל שינוי ב-`archive-data.js`** לעדכן את `?v=YYYYMMDD` בתגית הסקריפט ב-`archive.html`, אחרת שחקנים יראו גרסה ישנה.
4. **העיצוב הכהה נשאר.** צבעים רק דרך משתני ה-CSS שב-`:root`. אנדרואידים = `--android`, מכונות = `--machine`.
5. **Share Tech Mono לאנגלית, Heebo לעברית.** ב-`index.html` וב-`archive.html` הפונקציה `fixHebrew` מתקנת את זה בטעינה. אחרי הזרקת HTML חדש, לקרוא לה שוב.

## תוכן

- סתירה בין טקסטים על חוקי המשחק: `mechanics.html` קובע, ואת השאר מתקנים לפיו.
- הארכיון הוא תוכן פנים-משחקי בלבד, בלי הרשמה, כרטיסים או שיווק. הנוסח לפי הפוסטים בפייסבוק. לפני הוספה, לבדוק שאין כבר רשומה כזאת.
- הלארפ הוא חקר עולם ו-PvE. לא לנסח אותו כתחרות שבה מחנה אחד מנצח.

## פרטים שמופיעים בכמה מקומות

לפני שינוי, להריץ grep ולעדכן את כולם:

- **תאריך:** `C.about.stats` וגם `EVENT_DATE` (הספירה לאחור) ב-`index.html`
- **מיקום:** `C.about.stats` ולוג הטעינה ב-`index.html`
- **קישור לטופס ההרשמה:** `REGISTRATION_URL`, ועוד מופעים קשיחים ב-`index.html` וב-`quiz.html`
- **קישורי כרטיסים:** `TICKET_URL`, `TICKET_DISCOUNT_URL`, ועוד מופעים קשיחים ב-`index.html`
- **יכולות ודגמים:** `mechanics.html`, `C.factions` ב-`index.html`, `MODELS` ב-`quiz.html`

## בדיקה לפני פרסום

- להריץ `python3 -m http.server` ולפתוח את הדפים ששונו ברוחב 360px.
- אין שגיאות ב-console, אין גלילה לצדדים, והתפריט הנייד נפתח ונסגר.
- מסך הטעינה מופיע רק בכניסה ראשונה. כדי לדלג עליו: להוסיף `#about` לכתובת.
- אם השתנה הארכיון: `archive.html#ARC-008` עדיין פותח את הרשומה על האנדרואידים.
