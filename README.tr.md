# SAGE Audit — Türkçe

SAGE bir sayfayı üç açıdan inceler: teknik SEO, varlık tabanlı AEO ve AI yanıtlarında citation hazırlığı için GEO.

```bash
pip install sage-audit
sage audit https://example.com
```

API anahtarı, LLM veya GPU gerekmez. Gelişmiş embedding isteğe bağlıdır; kurulmazsa araç deterministik yerel yönteme döner. Sonuç teknik bir teşhistir, sıralama veya citation garantisi değildir.

[Hugging Face](https://huggingface.co/spaces/taqimolavi/sage-audit) · [PyPI](https://pypi.org/project/sage-audit/) · [GitHub](https://github.com/tmolavi/sage-audit)

<!-- ECOSYSTEM_INTEGRATION_START -->
## Mimari ve Ekosistem Entegrasyonu

- **Ecosystem Layer**: `Layer 4: GEO Intelligence`
- **Role**: Üç sütunlu SEO, Varlık AEO ve GEO HTML denetim motoru (`SageAuditor`); `mcp-geo-server` (`[sage]`) tarafından isteğe bağlı olarak kullanılır.
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
