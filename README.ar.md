# SAGE Audit — العربية

يفحص SAGE الصفحة من ثلاث زوايا: تحسين محركات البحث التقني، وAEO الخاص بالكيانات، وGEO للاستعداد للاستشهاد في إجابات الذكاء الاصطناعي.

```bash
pip install sage-audit
sage audit https://example.com
```

لا يحتاج إلى مفتاح API أو LLM أو GPU. الـ embedding المتقدم اختياري؛ وإذا لم يكن مثبتاً يستخدم البرنامج طريقة محلية حتمية. النتيجة تشخيص فني وليست ضماناً للترتيب أو الاستشهاد.

[Hugging Face](https://huggingface.co/spaces/taqimolavi/sage-audit) · [PyPI](https://pypi.org/project/sage-audit/) · [GitHub](https://github.com/tmolavi/sage-audit)

<!-- ECOSYSTEM_INTEGRATION_START -->
## البنية المعمارية والتكامل في المنظومة

- **Ecosystem Layer**: `Layer 4: GEO Intelligence`
- **Role**: محرك التدقيق الثلاثي للـ SEO وEntity AEO وGEO (`SageAuditor`)؛ يُستخدم اختيارياً عبر `mcp-geo-server` (إضافة `[sage]`).
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
