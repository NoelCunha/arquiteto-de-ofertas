# Arquiteto de Ofertas

<p align="center">
  <img src="assets/banner.png" alt="Arquiteto de Ofertas — 6 Agentes, Do Zero ao Lancamento" width="100%">
</p>

**Sistema completo de 6 agentes para criacao de produtos digitais low ticket — do zero ao lancamento.**

Uma skill para [Claude Code](https://docs.anthropic.com/en/docs/claude-code) que transforma uma ideia em um produto digital pronto para vender, com pesquisa de mercado, copy, pagina de vendas, criativos e estrategia de anuncios.

---

## O Que Faz

O Arquiteto de Ofertas e um sistema de 6 agentes especializados que trabalham em sequencia. Cada agente constroi sobre o trabalho do anterior, transformando uma ideia crua em um produto digital completo e pronto para lancamento.

```
Ideia → Pesquisa → Copy → VSL → Pagina → Criativos → Anuncios
         Agent 1   Agent 2  Agent 3  Agent 4   Agent 5    Agent 6
```

### Os 6 Agentes

| # | Agente | O Que Entrega |
|---|--------|---------------|
| 1 | **Analista de Mercado** | Relatorio de viabilidade, analise de oferta/demanda, mapa de dores (3 pilares), persona detalhada, veredito GO/NO-GO |
| 2 | **Copywriter de Produto** | Mecanismo unico batizado, arquitetura do funil (front-end + bumps + upsells + downsells), framework de promessa e garantia, banco completo de copy |
| 3 | **Roteirista de VSL & Copy de Vendas** | Roteiro VSL completo com 10 blocos cronometrados, copy da pagina de vendas com 12 secoes estruturadas |
| 4 | **Construtor de Pagina de Vendas** | Pagina HTML responsiva, mobile-first, sem frameworks externos, com placeholders para assets, Pixel e GTM |
| 5 | **Diretor de Criativos** | Especificacoes JSON para geracao de imagens (NanoBanana), 7 angulos de criativo, 4 formatos (feed, stories, landscape, carrossel) |
| 6 | **Estrategista de Trafego Pago** | Estrategia completa de Facebook/Meta Ads em 3 fases (validacao, otimizacao, escala), mapeamento de publicos, KPIs, budget, checklist de lancamento |

---

## Metodologia

A skill e fundamentada em duas metodologias comprovadas:

### Framework Fernando Miranda — Construcao de Ofertas Irresistiveis

**Formula central: Valor = Oportunidade - Risco**

- **Oportunidade:** Resultado concreto + menor tempo + menor esforco = "pilula magica"
- **Risco:** Reduzido por prova social, prova logica, autoridade e garantia
- **Mecanismo Unico:** O "como" diferenciado que te separa de todos os concorrentes
- **Teste do "friozinho na barriga":** Se a garantia nao te da um leve medo, esta timida demais

### Metodo Guissa Les — Pesquisa de Publico em 3 Pilares

| Pilar | Fonte | Tipo de Dor | Profundidade |
|-------|-------|-------------|-------------|
| 1 | YouTube (comentarios) | Dores comuns | O que as pessoas admitem em publico |
| 2 | Instagram (caixinhas) | Dores latentes | O que escondem mas confessam com anonimato |
| 3 | Lives | Dores cruas | A verdade nua entre pares |

### Principios Centrais

1. **Empatia antes de engenharia** — entender o cliente tao bem que o produto se vende sozinho
2. **COPY + X** — X e a pesquisa de publico, o fator mais importante
3. **Clareza mata confusao** — confusao e inimiga da conversao
4. **Promessa ousada → produto ousado** — a promessa forca o produto a ser excelente
5. **Novo o suficiente para gerar esperanca, conhecido o suficiente para ser crivel** — o equilibrio do mecanismo unico

---

## Instalacao

### Pre-requisitos

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) instalado e configurado
- Conta Anthropic com acesso ao Claude

### Instalacao Rapida (Recomendada)

Copie o arquivo da skill para o diretorio de comandos do Claude Code:

```bash
# Clonar o repositorio
git clone https://github.com/NoelCunha/arquiteto-de-ofertas.git

# Copiar a skill para o diretorio do Claude Code
cp arquiteto-de-ofertas/arquiteto-de-ofertas.md ~/.claude/commands/
```

### Instalacao Manual

1. Baixe o arquivo `arquiteto-de-ofertas.md` deste repositorio
2. Coloque-o na pasta `~/.claude/commands/` (global) ou `.claude/commands/` (por projeto)
3. Reinicie o Claude Code

### Verificar Instalacao

No Claude Code, digite `/` e procure por `arquiteto-de-ofertas` na lista de skills disponiveis.

---

## Como Usar

### 1. Ativar a Skill

No Claude Code, digite:

```
/arquiteto-de-ofertas
```

### 2. Responder as Perguntas Iniciais

A skill vai pedir 9 informacoes essenciais:

| # | Pergunta | Exemplo |
|---|----------|---------|
| 1 | Nicho/Mercado | Saude, financas, relacionamentos |
| 2 | Problema especifico | Insonia, zumbido no ouvido, ansiedade |
| 3 | Publico-alvo | Mulheres 40-60 anos, classe B/C |
| 4 | Tipo de produto | Ebook, video-aulas, protocolo, templates |
| 5 | Preco do front-end | R$47, R$67, R$97 |
| 6 | Assets existentes | Depoimentos, autoridade no nicho |
| 7 | Concorrentes conhecidos | Produtos similares que voce conhece |
| 8 | Idioma | pt-BR (padrao) ou ingles |
| 9 | Plataforma de vendas | Hotmart, Kiwify, Eduzz |

### 3. Acompanhar os 6 Agentes

Cada agente trabalha em sequencia. Apos cada entrega, voce pode:

- **Aprovar** → Proximo agente
- **Pedir ajustes** → O agente revisa antes de prosseguir
- **Voltar** → Retornar a um agente anterior para ajustar fundacoes

### 4. Receber as Entregas

Ao final dos 6 agentes, voce tera:

```
 Relatorio de viabilidade de mercado
 Mapa de dores (comuns, latentes, cruas)
 Persona com medos especificos
 Mecanismo unico batizado e ancorado
 Arquitetura do funil completo
 Framework de promessa e garantia
 Banco de copy (headlines, bullets, CTAs, objecoes)
 Roteiro VSL completo
 Copy da pagina de vendas
 Pagina HTML responsiva pronta
 JSON de criativos para geracao de imagens
 Estrategia completa de Facebook Ads
 Mapeamento de publicos
 KPIs e metricas de referencia
 Planejamento de budget (3 cenarios)
 Checklist de lancamento
 Arvore de decisao para escala
```

---

## Detalhamento dos Agentes

### Agent 1: Analista de Mercado

**Input:** Nicho e problema proposto pelo usuario
**Output:** Relatorio de viabilidade completo

O que ele faz:
- Pesquisa volume de busca e tendencias (Google Trends)
- Valida demanda no YouTube (views, comentarios, engajamento)
- Analisa sinais sociais (Instagram, TikTok, Facebook)
- Pesquisa em foruns e comunidades (Reddit, Quora)
- Mapeia concorrentes diretos (Hotmart, Kiwify, Eduzz, Udemy)
- Avalia nivel de sofisticacao do mercado (1 a 5)
- Executa pesquisa de dores nos 3 pilares (YouTube, Instagram, Lives)
- Define persona detalhada com medos especificos
- Emite veredito GO / CAUTION / NO-GO com score 1-10

**Criterio de parada:** Somente prossegue se o veredito for GO ou CAUTION.

### Agent 2: Copywriter de Produto

**Input:** Relatorio do Agent 1
**Output:** Arquitetura completa da oferta

O que ele faz:
- Cria o mecanismo unico (nome + definicao + ancoragem em provas existentes)
- Projeta o funil completo: front-end, order bumps, upsells, downsells
- Constroi o framework de promessa seguindo o padrao "pilula magica"
- Define a garantia usando o "teste do friozinho na barriga"
- Mapeia inevitabilidade e custo da inacao
- Gera banco de copy: 10 headlines, 5 subheadlines, 15+ bullets de beneficio, 10+ fascinations, 5 CTAs, tabela de objecoes/respostas

### Agent 3: Roteirista de VSL & Copy de Vendas

**Input:** Assets do Agent 2
**Output:** Roteiro VSL + Copy da pagina

O que ele faz:
- Escreve roteiro VSL completo com 10 blocos cronometrados (~16 min):
  - Gancho (0:00-0:30) → Identificacao (0:30-2:00) → Ruptura (2:00-3:00) → Historia (3:00-5:00) → Mecanismo (5:00-8:00) → Prova (8:00-10:00) → Oferta (10:00-13:00) → Garantia (13:00-14:00) → Custo da Inacao (14:00-15:00) → CTA Final (15:00-16:00)
- Estrutura copy da pagina com 12 secoes:
  - Above the fold → Identificacao → Por que outros falharam → Mecanismo unico → Produto → Bonus → Empilhamento → Garantia → Prova social → FAQ → Ultimo CTA → Footer

### Agent 4: Construtor de Pagina de Vendas

**Input:** Copy do Agent 3
**Output:** Arquivo HTML completo e responsivo

Especificacoes tecnicas:
- Mobile-first (85%+ do trafego brasileiro e mobile)
- HTML unico com CSS e JS inline
- Sem frameworks externos (zero Bootstrap, zero jQuery)
- Target: menos de 50KB
- Sistema de placeholders para assets reais
- Pixel do Facebook e GTM pre-configurados
- Elementos de conversao: sticky CTA, FAQ accordion, selo de garantia
- Breakpoints: mobile (<768px), tablet (768-1024px), desktop (>1024px)

### Agent 5: Diretor de Criativos

**Input:** Copy do Agent 2 + Pesquisa do Agent 1
**Output:** JSON completo com especificacoes de criativos

Formatos gerados:
| Formato | Dimensoes | Quantidade |
|---------|-----------|-----------|
| Feed Quadrado | 1080x1080 | 5-7 |
| Stories/Reels | 1080x1920 | 3-5 |
| Feed Paisagem | 1200x628 | 3-4 |
| Carrossel | 1080x1080 (x5) | 2-3 sets |

7 angulos de criativo:
1. Espelho/Frustracao — refletir a dor atual
2. Antes e Depois — mostrar transformacao
3. Autoestima/Vergonha Velada — tocar dor latente
4. Metodo do Mundo Real (UGC) — depoimento organico
5. Autoridade/Prova Logica — apelar ao racional
6. Urgencia/Custo da Inacao — motivar pela perda
7. Curiosidade/Mecanismo — gerar intriga sobre o metodo

Cada criativo e especificado em JSON com layers (background, imagem, textos, CTA), copy do anuncio (primary text, headline, description) e guidelines visuais.

### Agent 6: Estrategista de Trafego Pago

**Input:** Todos os outputs anteriores
**Output:** Estrategia completa de Facebook/Meta Ads

Estrutura em 3 fases:

**Fase 1 — Validacao (Dias 1-7)**
- Campanha de teste de criativos (CBO)
- 3 ad sets com publicos diferentes
- 5 ads por ad set (um por angulo)
- Regras de otimizacao (quando matar, quando escalar)

**Fase 2 — Otimizacao (Dias 8-21)**
- Escala dos vencedores com variacoes
- Novos publicos baseados nos dados
- Campanha de remarketing dedicada
- Criativos especificos para remarketing

**Fase 3 — Escala (Dia 22+)**
- Escala vertical (aumentar budget)
- Escala horizontal (novos publicos)
- Escala criativa (novos angulos)
- Escala de plataforma (Google, TikTok)

Inclui tambem:
- Mapeamento completo de publicos (frios, mornos, quentes, lookalikes)
- Tabela de KPIs com metas e acoes corretivas
- Diagnostico rapido (CPC alto? CTR baixo? Conversao ruim?)
- Planejamento de budget em 3 cenarios (conservador, moderado, agressivo)
- Checklist de lancamento pre/pos
- Arvore de decisao para escala

---

## Adaptacao ao Mercado Brasileiro

A skill foi projetada especificamente para o mercado brasileiro:

| Aspecto | Adaptacao |
|---------|-----------|
| Prova social | Depoimentos de pessoas comuns, nao celebridades |
| Historias | Pessoais e relatables ("Maria, de Curitiba") |
| Velocidade | Resultados em dias/semanas, nao meses |
| Credibilidade | Sem promessas perfeitas ("100% garantido" perde confianca) |
| Urgencia | Real, baseada na dor, nao em timers falsos |
| Pagamento | Parcelamento em 12x, desconto no PIX |
| Suporte | WhatsApp como canal de confianca |
| Design | Mobile-first (85%+ do trafego) |
| Tom | Informal mas respeitoso ("voce", nao "senhor") |

---

## Estrutura do Repositorio

```
arquiteto-de-ofertas/
├── README.md                    # Este arquivo
├── arquiteto-de-ofertas.md      # Arquivo da skill (copiar para ~/.claude/commands/)
├── docs/
│   ├── guia-instalacao.md       # Guia detalhado de instalacao
│   ├── exemplos-de-uso.md       # Exemplos praticos por nicho
│   └── metodologia.md           # Base teorica detalhada
├── examples/
│   └── exemplo-output.md        # Exemplo de output completo
└── LICENSE                      # Licenca MIT
```

---

## Exemplos de Nichos Testados

A skill funciona para qualquer nicho de info-produto, mas foi otimizada para:

- **Saude:** Emagrecimento, zumbido, insonia, TDAH, ansiedade, dores cronicas
- **Relacionamentos:** Reconquista, seduccao, comunicacao, casamento
- **Financas:** Renda extra, investimentos, organizacao financeira
- **Produtividade:** Foco, habitos, organizacao, gestao de tempo
- **Habilidades:** Ingles, programacao, design, culinaria, musica
- **Beleza:** Skincare, rejuvenescimento, cabelo, autoestima

---

## Dicas para Melhores Resultados

1. **Seja especifico na entrada** — "mulheres 40-60 com zumbido no ouvido" converte melhor que "saude"
2. **Confie no veredito do Agent 1** — se o mercado nao e viavel, mude de nicho
3. **Revise cada agente** — aprove somente quando estiver satisfeito
4. **Teste os criativos** — gere as imagens no NanoBanana e teste pelo menos 5 variacoes
5. **Siga o checklist de lancamento** — cada item existe por um motivo
6. **Nao pule o remarketing** — e onde esta o lucro real no low ticket

---

## Contribuindo

Contribuicoes sao bem-vindas! Se voce quer melhorar a skill:

1. Fork este repositorio
2. Crie uma branch (`git checkout -b feature/melhoria`)
3. Commit suas mudancas (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/melhoria`)
5. Abra um Pull Request

### Ideias para contribuicao:
- Novos angulos de criativo
- Templates de email marketing (follow-up pos-compra)
- Integracao com outras plataformas de anuncio (Google Ads, TikTok Ads)
- Traducao para ingles/espanhol
- Exemplos de output por nicho

---

## Licenca

Este projeto esta licenciado sob a licenca MIT — veja o arquivo [LICENSE](LICENSE) para detalhes.

---

## Autor

**Noel Cunha** — [GitHub](https://github.com/NoelCunha)

Criado com Claude Code por Anthropic.

---

> "O papel do marketing e conhecer tao bem o cliente e o mercado que o produto se ajusta a ele e vende sozinho." — Peter Drucker
