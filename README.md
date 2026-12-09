# دفتر 0.10.0

تطبيق أندرويد تسجل فيه ملاحظاتك بالصوت أو بالكتابة، ويرتبها لمهام ومقاضي ومواعيد. كل شي داخل الجوال.

**التنزيل:** [Daftar.apk](https://github.com/arabic-lion/daftar/raw/main/Daftar.apk) (أندرويد 8 وأحدث). التطبيق يحدّث نفسه من هنا.

بصمة SHA-256: `6cfa892922dcac7d9646d5a48a578b724c389baa552f1d54f1e90b55d5a16b2f`

## الجديد في 0.10.0
- تعديل الملاحظة: العنوان والنص، وزر «رتّبها من جديد» يطلّع العناصر من النص بعد التعديل، واللي عدّلته أو أنجزته يظل
- المهمة صار لها وقت، وتختار متى يذكرك (وقتها، أو قبلها بربع ساعة أو ساعة أو يوم، أو وقت تختاره)، وخانة للتفاصيل
- المواعيد تنفتح وتتعدل، وتتعدل معها في تقويم الجوال
- تحوّل المهمة لمقاضي والعكس، والنموذج يتعلم من كل تحويل
- تضيف مهمة أو غرض لملاحظة بيدك لو النموذج نساه، وتحفظ الملاحظة المكتوبة بدون ترتيب
- الحذف بعده «تراجع»، وشطب الروتينية بالغلط يتراجع، والمنجز يرجع من الأرشيف
- حذف الملاحظة يشيل مواعيدها من تقويم الجوال
- التذكيرات اللي فاتت والجوال طافي تطلع لما يشتغل
- النوافذ تسأل قبل ما تضيّع اللي كتبته
- تفريغ الصوت يوقف لو علق يكرر نفس الكلمة
- النموذج Audar بدقة Q8 صار خيار: أدق بنقطتين وأكبر بقرابة 0.9 قيقا
- خيار «ساعد في تحسين التفريغ» (مطفي): تصحيحاتك تنحفظ مع تسجيلاتها في مجلد دفتر عشان ندرب النموذج على صوتك

---

# Daftar 0.10.0

Android notes app: record or write, and it sorts your words into tasks, shopping and events, all on the phone.
Download: [Daftar.apk](https://github.com/arabic-lion/daftar/raw/main/Daftar.apk). The app updates itself from this page.

- Edit a note's title and text; “Sort again” takes the items from the edited text, keeping the ones you edited or finished
- Tasks now have a time, a reminder you choose (at the time, 15 min, 1 hour or 1 day before, or a time you pick), and a details field
- Events open and can be edited, and the change follows in your phone calendar
- Turn a task into shopping or the other way, and the model learns from each change
- Add a task or item to a note by hand if the model missed it, and save a written note without sorting
- Deleting now offers Undo, ticking a routine by mistake can be undone, and finished items can be restored from the archive
- Deleting a note removes its events from your phone calendar
- Reminders missed while the phone was off show up when it starts
- Sheets ask before throwing away what you typed
- Transcription stops if it gets stuck repeating the same word
- Audar at Q8 precision is now an option: two points more accurate and about 0.9 GB bigger
- “Help improve transcription” (off by default): your fixes are saved with their recordings in your Daftar folder so the model can be trained on your voice
