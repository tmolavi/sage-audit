# SAGE Audit — راهنمای فارسی

SAGE یک صفحه را از سه زاویه بررسی می‌کند: SEO فنی، AEO موجودیت و GEO برای آمادگی citation در موتورهای پاسخ.

```bash
pip install sage-audit
sage audit https://example.com
```

کلید API، LLM و GPU لازم نیست. embedding پیشرفته اختیاری است و در صورت نصب نبودن، ابزار از روش قطعی داخلی استفاده می‌کند. نتیجه تشخیص فنی همان صفحه است، نه تضمین رتبه یا citation آینده.

برای مشاهده‌ی دمو: [Hugging Face](https://huggingface.co/spaces/taqimolavi/sage-audit) · [PyPI](https://pypi.org/project/sage-audit/) · [GitHub](https://github.com/tmolavi/sage-audit)

<!-- ECOSYSTEM_INTEGRATION_START -->
## معماری و یکپارچه‌سازی در اکوسیستم

- **Ecosystem Layer**: `Layer 4: GEO Intelligence`
- **Role**: موتور ممیزی سه‌ستونی سئو تکنیکال، AEO موجودیت‌محور و GEO (`SageAuditor`)؛ قابل‌استفاده به‌صورت اختیاری در `mcp-geo-server` (افزونه `[sage]`).
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
