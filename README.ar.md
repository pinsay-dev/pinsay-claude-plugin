<img src="assets/icon.png" alt="PinSay" width="96" height="96">

# PinSay لـ Claude Code

[English](README.md) | العربية

إضافة لـ Claude Code تربطه بمنصة [PinSay](https://pinsay.dev). يترك فريقك تعليقات على موقعك، فيقرأ Claude Code التعليقات الجاهزة للتطبيق، ويعدّل الشيفرة، ثم ينفّذ commit ويعلّم التعليقات بأنها طُبّقت.

تضيف الإضافة:

- خادم PinSay MCP المستضاف (`https://app.pinsay.dev/mcp`)،
- مهارة واحدة (skill) هي `apply-feedback`، تصف دورة التطبيق،
- أمرين: `/pinsay:queue` و`/pinsay:apply`.

## التثبيت

```
claude plugin marketplace add pinsay-dev/pinsay-claude-plugin
claude plugin install pinsay@pinsay
```

## أول استخدام

يسجّل Claude Code دخولك إلى PinSay نيابةً عنك. شغّل `/mcp` في Claude Code، واختر `pinsay` ثم **Authenticate**. وإن تخطيت ذلك، فسيطلب منك تسجيل الدخول عند أول استدعاء لأداة من PinSay.

## الأوامر

- `/pinsay:queue [project]`: يعرض التعليقات الجاهزة للتطبيق. ولا يغيّر شيئًا.
- `/pinsay:apply [numbers]`: يطبّق التعليقات التي تحمل هذه الأرقام، أو كل التعليقات الجاهزة إن لم تحدّد أرقامًا.

## المساعدة

الإعداد وحل المشكلات: <https://pinsay.dev/docs/mcp.html>. الدعم: <https://pinsay.dev/support/>.

## إلغاء التثبيت

```
claude plugin uninstall pinsay
```

## الترخيص

MIT. راجع [LICENSE](LICENSE).
