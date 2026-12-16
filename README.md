# PinSay for Claude Code

A Claude Code plugin that connects Claude Code to [PinSay](https://pinsay.dev). Your team leaves comments on your
website, and Claude Code reads the ones that are ready, changes your code, commits, and marks them applied.

The plugin adds:

- the hosted PinSay MCP server,
- one skill, `apply-feedback`, that describes the apply loop,
- two commands: `/pinsay:queue` and `/pinsay:apply`.

## First use

Claude Code signs in to PinSay for you. Open the MCP menu in Claude Code, pick `pinsay` and choose **Authenticate**. If
you skip this, it asks you to sign in the first time a PinSay tool is called.

## Commands

- `/pinsay:queue [project]`: list the comments ready to apply. It changes nothing.
- `/pinsay:apply [numbers]`: apply the comments with those numbers, or all ready ones when you give none.

## Help

Read the [setup and troubleshooting guide](https://pinsay.dev/docs/mcp.html) or
[contact support](https://pinsay.dev/support/).

## بالعربية

إضافة لـ Claude Code تربطه بمنصة [PinSay](https://pinsay.dev). يترك فريقك تعليقات على موقعك، فيقرأ Claude Code التعليقات الجاهزة للتطبيق، ويعدّل الشيفرة، ثم ينفّذ commit ويعلّم التعليقات بأنها طُبّقت.

تضيف الإضافة:

- خادم PinSay MCP المستضاف،
- مهارة واحدة (skill) هي `apply-feedback`، تصف دورة التطبيق،
- أمرين: `/pinsay:queue` و`/pinsay:apply`.

### أول استخدام

يسجّل Claude Code دخولك إلى PinSay نيابةً عنك. افتح قائمة MCP في Claude Code، واختر `pinsay` ثم **Authenticate**. وإن تخطيت ذلك، فسيطلب منك تسجيل الدخول عند أول استدعاء لأداة من PinSay.

### الأوامر

- الأمر `/pinsay:queue [project]`: يعرض التعليقات الجاهزة للتطبيق. ولا يغيّر شيئًا.
- الأمر `/pinsay:apply [numbers]`: يطبّق التعليقات التي تحمل هذه الأرقام، أو كل التعليقات الجاهزة إن لم تحدّد أرقامًا.

### المساعدة

اقرأ [دليل الإعداد وحل المشكلات](https://pinsay.dev/docs/mcp.html) أو [تواصل مع الدعم](https://pinsay.dev/support/).

## License

MIT
