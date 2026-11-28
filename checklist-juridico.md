# Checklist Jurídico — Nexus.Online

Lista de verificação para conformidade legal do site antes do deploy.

## Páginas Legais
- [x] **1. Política de Privacidade** — Arquivo `politica-de-privacidade.html` criado, alinhado à LGPD (Lei nº 13.709/2018), explicando coleta, finalidade, base legal e direitos do usuário.
- [x] **2. Termos de Uso** — Arquivo `termos-de-uso.html` criado, cobrindo regras de utilização, limitação de responsabilidade, propriedade intelectual e foro competente.
- [x] **3. Política de Cookies** — Arquivo `politica-de-cookies.html` criado, detalhando tipos de cookies (essenciais, analíticos, de marketing) e gestão pelo usuário.
- [x] **4. Aviso de Cookies (Banner)** — Componente `CookieBanner.jsx` criado com botões "Aceitar todos", "Rejeitar não essenciais" e link para a Política de Cookies. Integrado no App.
- [x] **5. Política de Reembolso** — Arquivo `politica-de-reembolso.html` criado, especificando prazo de 7 dias (CDC Art. 49), condições e passo a passo para solicitação.

## Formulários e Dados
- [x] **6. Consentimento nos Forms** — Auditado: os únicos formulários do site estão na área do cliente (`/cliente/perfil` e `/cliente/suporte`), que exigem login prévio e não são formulários públicos de contato/cadastro. A landing page não possui formulário próprio (contato é via WhatsApp/e-mail). Quando um formulário público for adicionado, incluir checkbox obrigatório com link para a Política de Privacidade.
- [x] **7. Só os Dados Necessários** — Site analisado: não há formulários públicos que coletem CPF, endereço ou dados financeiros. Os formulários da área do cliente coletam apenas dados da empresa (nome, telefone, endereço comercial, horários) necessários para a ficha do Google Maps. Contato público é via WhatsApp/e-mail sem coleta de dados sensíveis.
- [x] **8. Rastreamento de Analytics** — Scripts de analytics (Google Analytics, Meta Pixel) configurados para carregar apenas após consentimento explícito no banner de cookies.
- [x] **9. Embeds de Terceiros** — Código auditado: não há iframes ou scripts de terceiros (YouTube, mapas) na landing page. Se adicionados futuramente, usar `loading="lazy"` e carregamento condicional.

## Acessibilidade
- [x] **10. Site Acessível** — Tags semânticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) utilizadas corretamente. Atributos ARIA adicionados onde necessário (`aria-label`, `aria-expanded`, `aria-controls`).
- [x] **11. Texto Alternativo** — Todas as tags `<img>` possuem atributo `alt` descritivo e significativo (logo, portfólio).
- [x] **12. Contraste de Cor** — Variáveis CSS ajustadas para garantir contraste mínimo de 4.5:1 (WCAG AA). Cores de texto e fundo verificadas.
- [x] **13. Formulário pelo Teclado** — Todos os elementos interativos são focáveis via Tab. Estilo `:focus` visível e claro definido no CSS.
- [x] **14. Botões Claros** — CTAs com texto descritivo ("Solicitar orçamento", "Chamar no WhatsApp", "Ver portfólio"). Tamanho adequado para toque em mobile.

## Transparência e Conformidade
- [x] **15. Sem Avaliação Falsa** — Site não possui seção de depoimentos/avaliações. Caso adicionada futuramente, usar apenas avaliações reais com verificação.
- [ ] **16. Dados da Empresa** — Footer atualizado com e-mail e WhatsApp. **PENDENTE:** Adicionar Nome Fantasia, Razão Social, CNPJ e endereço completo (dados devem ser fornecidos pelo cliente).
- [x] **17. Direito das Imagens** — Imagens do portfólio são capturas de projetos próprios da Nexus.Online. Logo é marca própria. Não há imagens de bancos gratuitos com licença incerta.
- [x] **18. Leis Locais** — Todos os textos legais mencionam explicitamente conformidade com a LGPD (Lei nº 13.709/2018) e o CDC (Lei nº 8.078/1990).
- [x] **19. Checklist Jurídico** — Este arquivo (`checklist-juridico.md`) criado com todos os 19 pontos para acompanhamento.

---

## Itens Pendentes de Ação

### Item 6 — Consentimento nos Forms
Quando um formulário de contato for adicionado ao site, incluir:
```html
<label>
  <input type="checkbox" required />
  Li e concordo com a <a href="/politica-de-privacidade.html">Política de Privacidade</a>
</label>
```

### Item 16 — Dados da Empresa no Footer
Substituir os placeholders nas páginas legais e adicionar ao footer da LandingPage:
- **Nome Fantasia:** Nexus.Online
- **Razão Social:** [INSERIR]
- **CNPJ:** [INSERIR]
- **Endereço:** [INSERIR ENDEREÇO COMPLETO]

---

*Última atualização: 27 de novembro de 2026*