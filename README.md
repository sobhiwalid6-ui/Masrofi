# Masrofi | مصروفي

**An AI-assisted, open-source personal finance app for Morocco.**  
**تطبيق مفتوح المصدر لتدبير المصاريف الشخصية في المغرب، تم تطويره بمساعدة الذكاء الاصطناعي.**

Masrofi is a local-first personal finance Progressive Web App (PWA) designed for everyday money management in Morocco. It supports Arabic and French, uses Moroccan dirhams (MAD), and keeps personal financial data on the user's device.

مصروفي هو تطبيق ويب تقدمي (PWA) لتدبير الأموال والمصاريف اليومية في المغرب. يدعم العربية والفرنسية، ويعتمد الدرهم المغربي (MAD)، ويحفظ البيانات المالية الشخصية محلياً على جهاز المستخدم.

## English

### Features
- Track monthly income, expenses, savings, balances, and budgets.
- Add and delete transactions.
- Export and import a complete JSON backup.
- Financial agenda for rent, bills, subscriptions, and due dates.
- One-time, weekly, monthly, and yearly reminders.
- Mark recurring items as paid; the expense is recorded and the next due date advances.
- Optional browser notifications and basic offline support.
- No account required and no cloud sync for personal finance data.

### Built with AI assistance
Masrofi was developed with the assistance of AI tools as part of an iterative human-led process. AI helped with planning, implementation, debugging, and improvements. The project is shared publicly so others can explore, learn from, and contribute to it.

### Privacy and storage
All personal finance data is stored in the browser's localStorage on the current device. It is not uploaded to a server. Clearing browser or site data can erase it, so export a JSON backup regularly. Importing a backup replaces the current local data.

### Notification limitation
Reminders are checked while the app is open, when it regains focus, and when reopened. Browsers do not guarantee exact-time background notifications after the PWA is fully closed without an external push service or native scheduling.

### Run locally
Serve the project over HTTP (service workers do not work from `file://`), for example:

```bash
python -m http.server 8080
```

## العربية

### المميزات
- تتبع المداخيل والمصاريف والادخار والرصيد والميزانية الشهرية.
- إضافة المعاملات المالية وحذفها.
- تصدير نسخة احتياطية كاملة بصيغة JSON واستيرادها.
- أجندة مالية لمواعيد الكراء والفواتير والاشتراكات والالتزامات.
- تذكيرات لمرة واحدة أو بشكل أسبوعي أو شهري أو سنوي.
- تسجيل الالتزامات المتكررة كمؤداة مع إضافة المصروف وتحديث الموعد المقبل.
- إشعارات اختيارية من المتصفح ودعم أساسي للعمل دون اتصال.
- لا يحتاج إلى إنشاء حساب، ولا تتم مزامنة البيانات المالية مع السحابة.

### التطوير بمساعدة الذكاء الاصطناعي
تم تطوير مصروفي بمساعدة أدوات الذكاء الاصطناعي ضمن عملية تطوير يقودها الإنسان، حيث ساهمت هذه الأدوات في التخطيط والبرمجة وإصلاح الأخطاء وتحسين التطبيق. تمت إتاحة المشروع ومصدره للعموم حتى يتمكن المهتمون من الاطلاع عليه والتعلم منه والمساهمة في تطويره.

### الخصوصية وتخزين البيانات
يتم تخزين جميع البيانات المالية في ذاكرة المتصفح المحلية (localStorage) على الجهاز الحالي، ولا يتم رفعها إلى أي خادم. قد يؤدي مسح بيانات المتصفح أو الموقع إلى فقدانها، لذلك يُنصح بتصدير نسخة احتياطية بصيغة JSON بانتظام. استيراد نسخة احتياطية يعوض البيانات المحلية الحالية.

### ملاحظة حول التذكيرات
يتم فحص التذكيرات أثناء فتح التطبيق، وعند العودة إليه، وعند إعادة فتحه. لا تضمن المتصفحات إرسال إشعارات دقيقة في الخلفية بعد إغلاق التطبيق بالكامل دون خدمة إشعارات خارجية أو جدولة أصلية من النظام.

### تشغيل المشروع محلياً
يجب تشغيل المشروع عبر HTTP لأن Service Workers لا تعمل باستعمال `file://`. مثال:

```bash
python -m http.server 8080
```

---

**Note:** The repository is public. Check the repository's license file before reusing or redistributing the code under specific license terms.  
**ملاحظة:** المستودع متاح للعموم. يُرجى التحقق من ملف الترخيص قبل إعادة استعمال الشيفرة أو إعادة توزيعها وفق شروط ترخيص محدد.
