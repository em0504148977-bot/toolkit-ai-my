---
name: cleanup-branch
description: ניקוי אחרי פיצ'ר שהסתיים — מופעל כשאומרים שהפיצ'ר הסתיים וה-PR מוזג. מעדכן את main, מוודא שה-branch של הפיצ'ר נמחק מהריפו המרוחק, מוחק את ה-branch המקומי (אחרי אישור), ומאמת שהוא לא נשאר ברשימה. Use when the user says a feature is finished / the PR was merged and wants leftover branches cleaned up. Uses only classic git commands.
metadata:
  type: project
---

# cleanup-branch

מטרה: אחרי שפיצ'ר הסתיים ו-PR מוזג ל-`main`, לא להשאיר branches ישנים שמבלבלים.

**כללים:**
- משתמשים **רק בפקודות git קלאסיות** (`git checkout`, `git pull`, `git fetch`, `git ls-remote`, `git push origin --delete`, `git branch`). לא משתמשים ב-`gh` או בכלים אחרים.
- לא מוחקים שום דבר בלי הסכמה של המשתמש במקרים שמפורטים למטה.
- לא כותבים מחדש היסטוריה (אין `reset --hard`, `rebase`, `push --force` על `main`). ראו CLAUDE.md — `main` מסונכרן עם Lovable.

## שלב 0 — לזהות את הפיצ'ר

- אם המשתמש נתן שם branch — משתמשים בו.
- אחרת: `git branch --show-current`. אם זה לא `main`, זה כנראה הפיצ'ר.
- אם אנחנו כבר על `main`: מחפשים את ה-PR האחרון שמוזג עם `git fetch --prune origin` ואז `git log --merges --oneline origin/main -5`, ומזהים את שם ה-branch מתוך הודעת המיזוג (`Merge pull request #N from <owner>/<branch>`). שואלים את המשתמש לאשר שזה הפיצ'ר הנכון לפני שממשיכים.
- לא מוחקים את `main`, ולא מוחקים branches אחרים (למשל `feat/...` אחרים). מוחקים רק את הפיצ'ר שנאמר או אושר.
- לפני המחיקה, לוודא שאנחנו לא על ה-branch שעומדים למחוק (אם כן, עוברים ל-`main` בשלב 1).

## שלב 1 — לעדכן את main

```sh
git checkout main
git pull
```

- אם `checkout` נכשל בגלל שינויים שלא נשמרו — עוצרים, מדווחים למשתמש מה מונע את המעבר, ולא מאפסים שינויים. מציעים שתי אפשרויות: `git stash push -m "<תיאור>" -- <קבצים>` (מומלץ, השינויים נשמרים ואפשר להחזיר עם `git stash pop`), או השארת השינויים כמו שהם. לא מבצעים `git checkout -- <קבצים>` (איפוס) בלי אישור מפורש.
- אם `pull` נכשל — עוצרים ומדווחים עם הפלט.

## שלב 2 — לוודא שה-branch נמחק מ-GitHub (המרוחק)

```sh
git fetch --prune origin
git ls-remote --heads origin <feature-branch>
```

- אם הפלט ריק — ה-branch כבר לא קיים ב-origin. ממשיכים.
- אם הפלט לא ריק — ה-branch עדיין קיים מרוחק. **שואלים את המשתמש לאישור** ("למחוק את `<feature-branch>` מ-origin?"). אחרי אישור:
  ```sh
  git push origin --delete <feature-branch>
  ```
- אם ה-PR עדיין לא מוזג (לא ברור מהשיחה) — שואלים לפני כל מחיקה מרוחקת.
- אימות מיזוג בלי `gh`: מחפשים ב-`git log origin/main --merges --oneline` הודעת מיזוג שמכילה את שם ה-branch. אם נמצאה — המיזוג אושר. אם לא נמצאה — עוצרים ושואלים את המשתמש, ולא מוחקים.

## שלב 3 — ה-branch המקומי

```sh
git branch --list <feature-branch>
```

- אם אין תוצאה — אין מה למחוק מקומית. ממשיכים.
- אם יש — **קודם שואלים את המשתמש:** "יש סיבה נוספת לשמור את `<feature-branch>` מקומית?" (עבודה שלא הועלתה, ניסוי, וכו').
  - אם המשתמש אומר שיש סיבה — לא מוחקים, מסמנים את זה בסיכום.
  - אם אין סיבה — מוחקים:
    ```sh
    git branch -d <feature-branch>
    ```
- `-d` (לא `-D`) בכוונה: הוא מסרב למחוק branch שלא נמצא ב-`main`. אם git מסרב — **לא** משתמשים ב-`-D` בלי אישור מפורש. מציגים למשתמש את ההודעה ושואלים. (אם מיזוג בסקוואש גורם לסירוב, זה צריך אימות לפני שכותבים את זה כעובדה.)

## שלב 4 — אימות סופי

```sh
git branch -a
```

- לוודא ש-`<feature-branch>` לא מופיע לא ב-branches המקומיים ולא ב-`remotes/origin/`.
- להציג למשתמש את רשימת ה-branches המלאה (`git branch -a`) ולאשר במפורש: "הפיצ'ר `<feature-branch>` לא נשאר ברשימה".
- אם הוא עדיין מופיע ב-`remotes/origin/` בלי שהוא ב-`ls-remote` — להריץ `git remote prune origin` ולבדוק שוב.

## סיכום למשתמש

בסוף, בקצרה:
- main עודכן (או מה נכשל).
- ה-branch המרוחק: נמחק / כבר לא היה / נשאר (ולמה).
- ה-branch המקומי: נמחק / לא היה / נשאר (ולמה).
- רשימת ה-branches הסופית, והאישור שהפיצ'ר לא נשאר בה.
