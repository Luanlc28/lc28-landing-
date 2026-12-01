# Entrega · rastreamento de anúncios (lc28.com.br)

## IDs
| Ferramenta | ID | Onde fica |
|---|---|---|
| Pixel Meta | 1668683394755970 | `index.html`, bloco `TRACK.META_PIXEL_ID` |
| GA4 | **[PENDENTE]** | `index.html`, bloco `TRACK.GA4_ID` |

Enquanto um ID estiver vazio, aquela ferramenta não carrega. O aviso de cookies aparece porque o pixel já está preenchido.

## O que mede
| Ação | Meta | GA4 |
|---|---|---|
| Página carregada | `PageView` | `page_view` (automático) |
| Clique em botão de WhatsApp | `Contact` | `contact_whatsapp` |
| Diagnóstico gravado (site ou WhatsApp) | `Lead` | `generate_lead` |
| Rolou 75% da página | — | `scroll_75` |

`Lead` só dispara depois que o Supabase confirma a gravação.

## UTMs
- `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid` e `gclid` ficam guardados na sessão.
- Vão junto no lead (campo `origem` da tabela `lc28_leads`) e no fim da mensagem do WhatsApp: `[origem: campanha/conteúdo]`.
- Padrão: `utm_source=meta|google`, `utm_medium=pago`, `utm_campaign=<cliente>-<oferta>-<aaaamm>`, `utm_content=<criativo>`.

## Teste (01/12/2026, com IDs de teste, celular e computador)
- Sem IDs: sem aviso, sem scripts do Meta/Google, sem erros. CNPJ aparece no rodapé.
- Com IDs: aviso aparece; nada carrega antes do aceite. Aceitar: `PageView` + GA4 config. Recusar: nada carrega.
- Clique no WhatsApp: `Contact` / `contact_whatsapp` uma vez. Envio: `Lead` / `generate_lead` uma vez. Rolagem: `scroll_75`.
- Link com UTMs: mensagem termina em `[origem: lc28-landing-202612/video1]`.
- Escolha lembrada ao recarregar.

**Falta:** com os IDs reais, conferir no Meta Pixel Helper e no GA4 DebugView em produção.
