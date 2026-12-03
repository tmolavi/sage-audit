# SAGE Audit — Azərbaycan dili

SAGE səhifəni üç istiqamətdə yoxlayır: texniki SEO, obyekt əsaslı AEO və süni intellekt cavablarında sitat hazırlığı üçün GEO.

```bash
pip install sage-audit
sage audit https://example.com
```

API açarı, LLM və ya GPU tələb olunmur. Qabaqcıl embedding istəyə bağlıdır; quraşdırılmadıqda alət deterministik lokal üsuldan istifadə edir. Nəticə texniki diaqnostikadır, sıralama və ya sitat zəmanəti deyil.

[Hugging Face](https://huggingface.co/spaces/taqimolavi/sage-audit) · [PyPI](https://pypi.org/project/sage-audit/) · [GitHub](https://github.com/tmolavi/sage-audit)

<!-- ECOSYSTEM_INTEGRATION_START -->
## Memarlıq və Ekosistem İnteqrasiyası

- **Ecosystem Layer**: `Layer 4: GEO Intelligence`
- **Role**: Üç sütunlu SEO, Varlıq AEO və GEO HTML audit mühərriki (`SageAuditor`); `mcp-geo-server` (`[sage]`) tərəfindən isteğe bağlı istifadə olunur.
- **Core OS**: [`molavi-agentic-os`](https://github.com/tmolavi/molavi-agentic-os) | **Evolving Memory**: [`tm-second-brain`](https://github.com/tmolavi/tm-second-brain) | **MCP GEO Facade**: [`mcp-geo-server`](https://github.com/tmolavi/mcp-geo-server)
<!-- ECOSYSTEM_INTEGRATION_END -->
