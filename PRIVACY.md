# سياسة الخصوصية — remac

آخر تحديث: 27 ديسمبر 2026

remac تطبيق للتحكم بجهاز الماك من الآيفون. يتكوّن من تطبيقين: remac على الآيفون، وremac على الماك.

## باختصار
- **ما عندنا حسابات ولا تسجيل دخول.**
- **ما نجمع أي بيانات عنك**، ولا نستخدم أي أدوات تتبّع أو إحصائيات أو إعلانات.
- **ما عندنا خوادم تخزّن بياناتك.** كل شي يبقى على أجهزتك.

## وش يبقى على أجهزتك بس
- **شاشة الماك وصوته وما تكتبه:** تنتقل من الماك لجوالك مباشرة، ومشفّرة (TLS)، وما تنحفظ في أي مكان.
- **كلمة سر الماك (لزر البصمة وفتح القفل):** تنحفظ في جوالك بس، داخل سلسلة المفاتيح (Keychain)، محمية بـ Face ID، وما تدخل في أي نسخة احتياطية أو iCloud. ما تنرسل للماك إلا لما تضغط الزر، والماك ما يكتبها إلا في خانة كلمة سر أو في شاشة القفل.
- **مفاتيح الربط بين الجوال والماك:** كل جهاز يحتفظ بمفتاحه.
- **البحث في ملفات الماك، وصحة الماك، وما يشتغل في Music وSpotify:** كلها تُقرأ داخل ماكك وتُعرض في جوالك بس.

## متى تمر بيانات على طرف ثاني
1. **الاتصال من خارج البيت:** يمر عبر وسيط (relay) على Cloudflare. المحتوى مشفّر من طرف لطرف بين جوالك وماكك، فلا نحن ولا Cloudflare نقدر نقرأه. اللي ممكن يظهر للوسيط: عنوان الـ IP، ووقت الاتصال، وكمية البيانات.
2. **الكتابة بالصوت:** يتحوّل الكلام لنص داخل الجوال إذا كان الجهاز يدعم ذلك للغة المختارة. وإذا ما يدعمه، يرسل iOS الصوت لـ Apple لتحويله، حسب [سياسة خصوصية Apple](https://www.apple.com/legal/privacy/).
3. **التحديثات:** تطبيق الماك يسأل GitHub إذا فيه نسخة جديدة، فيظهر لـ GitHub عنوان الـ IP فقط.
4. **إشعارات الماك على الجوال وهو مقفول (إذا فعّلتها):** تمر عبر خدمة الإشعارات من Apple (APNs).

## الصلاحيات اللي يطلبها remac
- **على الماك:** تسجيل الشاشة (عشان تشوفها في جوالك)، والتحكم (Accessibility، عشان الماوس والكيبورد)، والتحكم في Music وSpotify (اختياري، لعرض اللي يشتغل).
- **على الآيفون:** Face ID (قفل التطبيق وحماية كلمة السر)، والكاميرا (لمسح كود الربط)، والمايكروفون والتعرّف على الكلام (للكتابة بالصوت فقط، ووقت ما تضغط الزر)، والشبكة المحلية (للعثور على ماكك).

## الأطفال
remac ما هو موجّه للأطفال تحت 13 سنة، وما نجمع بيانات من أي أحد.

## التواصل
لأي سؤال عن الخصوصية: info@flamson.sa

---

# Privacy Policy — remac

Last updated: December 27, 2026

remac lets you control your Mac from your iPhone. It has two apps: remac for iPhone and remac for Mac.

## In short
- **No accounts, no sign-in.**
- **We collect no data about you.** No tracking, analytics or ads.
- **We run no servers that store your data.** Everything stays on your devices.

## What stays on your devices only
- **Your Mac's screen, sound and what you type** go from your Mac to your iPhone directly, encrypted (TLS), and are not stored anywhere.
- **Your Mac password (for the Touch ID key and unlocking)** is kept only on your iPhone, in its Keychain, behind Face ID, and is never backed up or synced to iCloud. It is sent to your Mac only when you press the key, and the Mac types it only into a password field or its lock screen.
- **Pairing keys:** each device keeps its own.
- **File search, Mac health and what plays in Music or Spotify** are read on your Mac and shown on your iPhone only.

## When data passes through someone else
1. **Connecting from outside your home** goes through a relay on Cloudflare. The content is end-to-end encrypted between your iPhone and your Mac; neither we nor Cloudflare can read it. The relay can see IP addresses, connection times and data volume.
2. **Voice typing** is turned into text on your iPhone when it supports this for the chosen language; otherwise iOS sends the audio to Apple to transcribe it, under [Apple's privacy policy](https://www.apple.com/legal/privacy/).
3. **Updates:** remac for Mac asks GitHub whether a new version exists; GitHub sees only your IP address.
4. **Mac notifications on a locked iPhone (if you turn them on)** pass through Apple's push notification service (APNs).

## Permissions
- **Mac:** Screen Recording (to show your screen on your iPhone), Accessibility (for the mouse and keyboard), and automation of Music and Spotify (optional, to show what plays).
- **iPhone:** Face ID (app lock and password protection), camera (to scan the pairing code), microphone and speech recognition (voice typing only, while you press the button), local network (to find your Mac).

## Children
remac is not directed at children under 13, and we collect no data from anyone.

## Contact
Privacy questions: info@flamson.sa
