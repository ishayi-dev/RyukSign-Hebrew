# RyukSign בעברית

פורק של [RyukSign](https://github.com/faroukbmiled/RyukSign) (שבעצמו פורק של Feather) עם תרגום עברי מלא.
רישיון GPL-3.0, כמו המקור. שם האפליקציה והמיתוג לא שונו.

## מה שונה מהמקור
- נוספה שפת עברית (`he`) לכל המחרוזות ב־`RyukSign/Resources/Localizable.xcstrings` (1,499 מחרוזות; 7 מחרוזות מסומנות shouldTranslate=false במקור ולא תורגמו) ובווידג'ט (33 מחרוזות), כולל צורות רבים (one/two/other).
- `he` נוספה ל־knownRegions בפרויקט.
- נוסף `Settings.bundle/he.lproj`.
- נוסף workflow בנייה: `.github/workflows/build-hebrew.yml`.

אין בורר שפה בתוך האפליקציה — העברית מופיעה כששפת המכשיר עברית.

## בנייה
ה־workflow רץ על macos-latest, בוחר את ה־Xcode החדש ביותר הזמין, מריץ `make` (בנייה לא חתומה, CODE_SIGNING_ALLOWED=NO) ומעלה IPA כ־artifact. בהרצה ידנית (workflow_dispatch) הוא גם יוצר Release.

שים לב: המקור דורש Xcode 27. אם ה־runner של GitHub עדיין לא מציע Xcode 27, הבנייה עלולה להיכשל עד שיתווסף — במקרה כזה אפשר לבנות על מק מקומי עם Xcode 27 באמצעות `make`.
