# Fundação Net do Bem — Versão V6 (Destaque Pesquisa Nacional + Menu Compacto)

- **Data:** 26 de novembro de 2026
- **Ambiente de Produção (Vercel):**
  - Home: `https://www.netdobem.org.br/`
  - Contato: `https://www.netdobem.org.br/contato`
  - Convite: `https://www.netdobem.org.br/convite`
- **Portal da Pesquisa (Replit — independente, não alterado):** `https://portal.netdobem.org.br/`

## Principais Alterações da V6
1. **Nova Seção de Destaque da Pesquisa Nacional (`#pesquisa-nacional`):**
   - Posicionada na Home **logo antes de Propósito Institucional** (`#proposito`).
   - Segue a identidade visual oficial do Portal (`#3F7D59` / `#2F6F4C`), convidando casas de acolhimento e organizações sociais a participarem da pesquisa com CTA direto para `https://portal.netdobem.org.br/`.
   - Ilustração de apoio otimizada em WebP (`public/v6/pesquisa-mapeamento-netdobem.webp`).
2. **Menu Superior (Desktop e Mobile) com "Pesquisa":**
   - Adicionado o item **Pesquisa** no menu principal (desktop e mobile) apontando para `https://portal.netdobem.org.br/`.
   - Ajustados espaçamentos, fontes (`clamp(1.45rem, 6.2vw, 2.2rem)`) e altura/espessura do botão **Quero ajudar** (`min-height: 48px`) no menu mobile (`.nav--open`), incluindo media query para telas menores (`max-height: 700px`), eliminando a necessidade de rolagem (rollup) no menu mobile.
3. **Verificação Pré-Deploy:**
   - Confirmado que `/`, `/contato` e `/convite` em `https://www.netdobem.org.br/` respondiam `HTTP 200 OK` correspondendo exatamente ao commit `f491961` antes desta atualização.
   - Mantidos todos os redirecionamentos `301` de `/pesquisa`, `/mvp`, `/mvp-2` e `/mvp-3` para `https://portal.netdobem.org.br/` em `vercel.json`.
