# dr.eslam-review-skills

مهارات مراجعة كود لـClaude Code، وملف GitHub Action واحد يشغّلها على كل Pull Request في أي مشروع.

المراجعة على طريقة CodeRabbit: ملخص للتغيير، ملاحظات على السطور بثلاث درجات (حرج / مهم / ملاحظة)، ثم قرار: يُدمج أو لا. التقرير بالعربية.

## المهارات

| المهارة | لأي مشروع |
|---|---|
| [`horizon-code-review`](skills/horizon-code-review/SKILL.md) | تطبيقات Frappe / ERPNext (فروق ١٥ و١٦، الصلاحيات، الخطّافات، منصة SaaS) |
| [`general-code-review`](skills/general-code-review/SKILL.md) | كل ما عدا ذلك: Flutter / Dart، Next.js / TypeScript / Node، Firebase، PHP |

الـAction يختار تلقائيًّا: مشروع فيه `hooks.py` بجانب `modules.txt` يأخذ `horizon-code-review`، وغيره يأخذ `general-code-review`.

## ربط مشروع بالمراجعة الآلية

1. انسخ [`examples/claude-review.yml`](examples/claude-review.yml) إلى `.github/workflows/claude-review.yml` في المشروع.
2. أضف سرّ المصادقة للمشروع (واحد من الاثنين):

   ```bash
   gh secret set ANTHROPIC_API_KEY --repo OWNER/REPO
   ```

   أو `CLAUDE_CODE_OAUTH_TOKEN` الناتج من `claude setup-token`.
3. ثبّت [تطبيق Claude على GitHub](https://github.com/apps/claude) للمشروع.

بعدها كل Pull Request (غير المسودّات، ومن فروع المشروع نفسه لا من fork) يحصل على تعليق مراجعة، ويتحدّث مع كل دفع جديد.

لفرض مهارة بعينها بدل الاختيار التلقائي:

```yaml
    uses: dreslamat-ai/dr.eslam-review-skills/.github/workflows/review.yml@v1
    with:
      skill: horizon-code-review
```

## الاستعمال محليًّا في Claude Code

```bash
git clone https://github.com/dreslamat-ai/dr.eslam-review-skills ~/.claude/review-skills
mkdir -p ~/.claude/skills
ln -sfn ~/.claude/review-skills/skills/general-code-review ~/.claude/skills/general-code-review
ln -sfn ~/.claude/review-skills/skills/horizon-code-review ~/.claude/skills/horizon-code-review
```

للتحديث لاحقًا: `git -C ~/.claude/review-skills pull`. ثم داخل أي مشروع قل: «راجع الكود» أو «ينفع أدمج؟».

## حدود

- المراجعة قراءة فقط: لا تعدّل الكود ولا تمنع الدمج. القرار في التعليق توصية.
- لا تشغّل المشروع ولا اختباراته. ما لم يُفحص يُذكر في آخر كل تقرير.
- كل تشغيل يُحاسَب على مفتاح الـAPI الخاص بالمشروع.

## تعديل المهارات

عدّل `skills/<name>/SKILL.md` وادفع إلى `main`، ثم حرّك الوسم ليصل لكل المشاريع:

```bash
git tag -f v1 && git push -f origin v1
```
