---
title: "דוח למשמרת"
permalink: /lessons/report/
---

צוות הערב זקוק למספר המדידות שסומנו לבדיקה. הלולאה בודקת כל מדידה ומעדכנת את המונה `alert_count`.

```python
readings = [1.2, 2.4, 1.8]
alert_count = 0

for wave_height in readings:
    if wave_height >= 2.0:
        alert_count += 1

print("Review:", alert_count)
```

## הודעת המשמרת

<p lang="en" dir="ltr">One reading needs review. Check the 08:00 entry before the supply boat arrives.</p>

בדוגמה אפשר לייצג את כתובת יומן התחנה באמצעות הקישור <a dir="ltr" href="https://example.org/?station=lighthouse">https://example.org/?station=lighthouse</a>.

הוסיפו לרשימה מדידה של `2.1` מטרים, הריצו שוב ועדכנו את הודעת המשמרת.

[חזרה לקריאת התצפיות]({{ '/lessons/readings/' | relative_url }}) · [דף הבית]({{ '/' | relative_url }})
