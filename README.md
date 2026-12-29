# شيروتي القاهرة | Cerutte Cairo – منيو رقمي

موقع ثابت: `index.html` وفولدر `images`. مفيش أي build.

## الرفع على GitHub Pages
1. اعمل مستودع جديد على github.com.
2. ارفع محتويات الفولدر (index.html و images و README.md) على جذر المستودع.
3. Settings ثم Pages ثم Source: Deploy from a branch، اختار main و / (root) ثم Save.
4. الموقع يشتغل بعد دقيقة على https://USERNAME.github.io/REPO/

## الإعدادات
في أول السكريبت داخل `index.html` فيه كتلة `CONFIG`:
- `sheetUrl`: لينك نشر الجدول (CSV). فاضي = الموقع يعرض المنيو المدمج.
- `whatsapp`: رقم الواتساب بصيغة دولية بدون + (للتواصل فقط).
- `social`: لينكات إنستغرام وفيسبوك وتيك توك.
- `mapUrl` و `reviewUrl`: لينك خريطة جوجل ولينك التقييم.
أي خانة فاضية بيتخفى زرارها تلقائيًا.
