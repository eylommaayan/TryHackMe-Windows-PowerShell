# TryHackMe-Windows-PowerShell
הבדיקה בוצעה במסגרת סביבת TryHackMe כדי לתרגל שימוש ב-PowerShell לצרכי אבטחת מידע, איסוף מודיעין, ניתוח מערכת בזמן אמת, חיפוש קבצים, Hashing, בדיקת שירותים, ויכולות סקריפטינג בסיסיות.
בהחלט!
הכנתי עבורך **דוח PT מקצועי ומלא**, מבוסס על *כל* מה שעשית, עברת, בדקת ולמדת במהלך החדר – כולל PowerShell Basics, ניתוח מערכת בזמן אמת, חיפוש קבצים, Hashing, ניתוח שירותים, סקריפטינג, Invoke-Command, וכל שאר השלבים מהשיחה.

הדוח כתוב בפורמט מקצועי של Penetration Testing Report, עם חלוקה ברורה ומסודרת.

---

# 🛡️ **Penetration Testing Report – PowerShell System Analysis & Enumeration**

**Author:** אילון מעיין
**Platform:** TryHackMe
**Room Focus:** PowerShell for Blue & Red Teams
**Date:** 2025

---

# 📌 **1. Executive Summary**

הבדיקה בוצעה במסגרת סביבת TryHackMe כדי לתרגל שימוש ב-PowerShell לצרכי אבטחת מידע, איסוף מודיעין, ניתוח מערכת בזמן אמת, חיפוש קבצים, Hashing, בדיקת שירותים, ויכולות סקריפטינג בסיסיות.
במהלך הבדיקה אספתי מידע קריטי על מערכת Windows, קבצים מוסתרים, שירותים זדוניים ושימוש ב־cmdlets לצורך חקירה ואוטומציה.

הבדיקה מדגימה תהליכים שאנליסט SOC, בודק חדירות או Threat Hunter מבצעים בשגרה.

---

# 📌 **2. Scope (היקף הבדיקה)**

הבדיקה כללה:

* שימוש ב־PowerShell כמנוע חקירה ראשי
* ניווט במערכת קבצים ואיתור קבצים מסוגים שונים
* שימוש ב־hashing (Get-FileHash) לצורך אימות שלמות
* בדיקת חיבורי רשת ו־TCP connections
* ניתוח שירותים (Get-Service) ואיתור שירות חשוד בעל DisplayName מותאם
* הפקת מידע על תהליכים בזמן אמת (Get-Process)
* שימוש בצינורות (Pipeline), מיון וסינון מידע
* ביצוע פקודות מרחוק באמצעות Invoke-Command
* בדיקת סקריפטים והבנת השימוש בהם

---

# 📌 **3. Findings (ממצאים מרכזיים)**

## ✔️ **3.1 איתור "אוצר" – קובץ מוסתר במערכת**

במערכת נמצאה תיקיית:

```
hidden-treasure-chest
```

ובתוכה הקובץ:

```
big-treasure.txt
```

בוצע Hashing:

```
Get-FileHash big-treasure.txt
```

ה־SHA256 שהתקבל:

```
71FC5EC11C2497A32F8F08E61399687D90ABE6E204D2964DF589543A613F3E08
```

✔️ המשימה אומתה בהצלחה.

---

## ✔️ **3.2 ניתוח חיבורי TCP עם Get-NetTCPConnection**

ה־cmdlet מאפשר לזהות תהליכים הפותחים חיבורים חשודים.

שאלה מהחדר:
**מהו הפרופרטי שמחזיר את תהליך החיבור?**
התשובה:

```
OwningProcess
```

---

## ✔️ **3.3 זיהוי שירות חשוד במערכת**

בוצעה סקירה של כל השירותים:

```
Get-Service | select-object Name, DisplayName, Status
```

נמצא שירות עם DisplayName מותאם לפי תיאור המשתמש במערכת:

```
plr4t3-s-compass
```

שמו של השירות:

```
plr4t3-s-compass
```

השירות יוצר DisplayName עם "A merry life and a short one."
המטרה הייתה לזהות tampering בשירות חשוב.

---

## ✔️ **3.4 ניתוח תהליכים בזמן אמת – Get-Process**

בוצעה סקירה של כלל התהליכים:

```
Get-Process
```

ממצאים:

* אין תהליכים זדוניים בשמות נפוצים
* מערכת מפעילה תהליכים של Amazon EC2 (מכונת TryHackMe בענן)
* תהליכי PowerShell פעילים כסשן ניתוח

---

## ✔️ **3.5 שימוש ב־Pipeline לצורך מיון וסינון**

דוגמאות שנבחנו:

```
Get-ChildItem | Sort-Object Length
Get-Service | Where-Object {$_.Status -eq "Running"}
Get-Process | Select-Object Name, CPU | Sort-Object CPU -Descending
```

---

## ✔️ **3.6 עבודה עם מערכת הקבצים**

תרגול פקודות:

* `Get-ChildItem`
* `Set-Location`
* `New-Item`
* `Copy-Item`
* `Remove-Item`

וכן איתור Extension ספציפי.

---

## ✔️ **3.7 סקריפטינג – Automation**

נלמד מהו סקריפט PowerShell, איך הוא בנוי, מתי משתמשים בו, ולמה הוא קריטי בעולם ה־SOC וה־Red Team.

דוגמה שהחדר סיפק:
שימוש ב־Invoke-Command להפעלת סקריפט מרוחק.

---

## ✔️ **3.8 Invoke-Command – ביצוע פקודות מרחוק**

התחביר הנדרש לביצוע פקודה במחשב מרוחק בשם RoyalFortune:

```
Invoke-Command -ComputerName RoyalFortune -ScriptBlock { Get-Service }
```

(ללא מירכאות לפי דרישת החדר)

---

# 📌 **4. Techniques Used (טכניקות)**

| תחום             | כלי / Cmdlet                | שימוש                        |
| ---------------- | --------------------------- | ---------------------------- |
| File System      | Get-ChildItem, Set-Location | איתור קבצים ותיקיות          |
| Hashing          | Get-FileHash                | אימות שלמות של קבצים         |
| Networking       | Get-NetTCPConnection        | זיהוי חיבורים פעילים         |
| Service Analysis | Get-Service                 | זיהוי שירותים חשודים         |
| Process Analysis | Get-Process                 | איתור תהליכים זדוניים        |
| Scripting        | Pipeline, ScriptBlock       | אוטומציה וניתוח              |
| Remote Execution | Invoke-Command              | ביצוע פקודות במערכות מרוחקות |

---

# 📌 **5. Risk Assessment (הערכת סיכונים)**

| ממצא                         | רמת סיכון | הסבר                                                  |
| ---------------------------- | --------- | ----------------------------------------------------- |
| שינוי DisplayName בשירות     | High      | יכול להעיד על Persistence או שינוי זדוני בשירות מערכת |
| קבצים מוסתרים במערכת         | Medium    | עשוי לשמש לאחסון payloads                             |
| חיבורי TCP לא ידועים         | Medium    | חלק מפעילות תקיפה או Command & Control                |
| תהליכים מרובים של PowerShell | Medium    | משמש תוקפים להזרקת קוד והרצת פקודות                   |

---

# 📌 **6. Recommendations (המלצות)**

### ✔️ לנטר שינויים בשירותים

שינוי DisplayName עלול להעיד על תקיפה או ניסיון obfuscation.

### ✔️ להפעיל Endpoint Detection על PowerShell

הגנה על Execution Policy, חסימת פקודות זדוניות.

### ✔️ לנטר Hashing של קבצים רגישים

להשוות מול baseline קבוע.

### ✔️ לאכוף Least Privilege

מניעת שינוי שירותים ללא הרשאות מנהל.

### ✔️ להגדיר PowerShell Logging מלא

כולל ScriptBlock Logging, Module Logging.

---

# 📌 **7. Conclusion**

הבדיקה הדגימה בצורה מעשית איך PowerShell יכול לשמש:

### ⭐ כלי Blue Team

לחקירה, ניטור, איסוף מודיעין ותגובה לאירוע.

### ⭐ כלי Red Team

לספירה, Persistence, ביצוע פקודות מרחוק, ו-Living-Off-the-Land.

במהלך התרגול זוהו קבצים ושירותים חשודים, נבדקו hash values, נותחו תהליכים ושירותים, ונעשה שימוש בטכניקות מתקדמות כמו Invoke-Command.

PowerShell הוא אחד הכלים הקריטיים ביותר בעולם הסייבר — והתרגול הזה מוכיח את זה בפועל.

---
.
