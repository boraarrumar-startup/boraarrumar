# BoraArrumar!
## Guia de Identidade Visual

**Brand Identity & Design System**

GovTech • Inteligência Urbana • Participação Popular

Pernambuco, Brasil — 2025

---

## 1. Conceito da Marca

### Ideia Central

O BoraArrumar! é uma convocação. Não um serviço. Não um portal. Uma chamada direta ao cidadão nordestino que já sabe o que está errado na sua rua — e agora tem ferramenta para cobrar.

A marca carrega a energia de quem não pede permissão para denunciar: registra, geolocaliza, acumula peso coletivo e mostra para o poder público que a cidade está de olho.

### Emoção Transmitida

- Ação imediata — não é reclamação, é pressão organizada
- Pertencimento coletivo — "nós" contra o descaso
- Confiança técnica — dados, mapas, transparência
- Orgulho local — do nordeste, para a cidade

### Diferenciação

Apps governamentais tradicionais comunicam institucionalidade, lentidão e formulário. O BoraArrumar! comunica urgência, tecnologia e resultado.

| Apps Governamentais | BoraArrumar! |
|---|---|
| Formulários longos | Foto + local = feito |
| Tom burocrático | Tom combativo e direto |
| Visual de órgão público | Visual urbano e tecnológico |
| Sem retorno ao cidadão | Gamificação + recompensas |
| Dados fechados | Transparência fiscal aberta |
| Estética densa e cansativa | Interface mobile-first limpa |

---

## 2. Tipografia

### Tipografia Principal — Inter

**Nome:** Inter
**Criador:** Rasmus Andersson / Google Fonts (open source)
**Aplicação:** Logotipo, títulos, botões, labels de UI, app inteiro

#### Justificativa Estratégica

Inter foi projetada especificamente para interfaces digitais e leitura em telas. Suas letterforms neutras com abertura generosa garantem legibilidade até em 12px. O estilo neo-grotesco comunica tecnologia sem pretensão — exatamente o tom do BoraArrumar!: direto, funcional, sem enrolação.

O "!" do nome da marca ganha força visual com o peso Bold da Inter, reforçando urgência sem demandar fonte display específica.

#### Pesos Recomendados

- Inter Bold (700) — Logotipo, títulos H1/H2, botões CTA
- Inter SemiBold (600) — Subtítulos, labels, destaques
- Inter Regular (400) — Corpo de texto, descrições
- Inter Medium (500) — Metadados, timestamps, UI secundária

#### Fallbacks

```
"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif
```

---

### Tipografia Secundária — Space Grotesk

**Nome:** Space Grotesk
**Criador:** Florian Karsten / Google Fonts (open source)
**Aplicação:** Dados no mapa, valores numéricos, cartões de estatísticas, destaques de transparência fiscal

#### Justificativa Estratégica

Space Grotesk traz caráter técnico e levemente não-conformista. Seus números tabulares são ideais para exibir quantidade de denúncias, valores de gasto público e coordenadas GPS. Diferencia dados de texto narrativo, criando hierarquia visual clara no mapa inteligente.

Quando usada em conjunto com Inter, Space Grotesk assume o papel de voz técnica da plataforma — os números que provam o que o cidadão já sabia.

#### Fallbacks

```
"Space Grotesk", "DM Sans", "IBM Plex Sans", sans-serif
```

---

### Escala Tipográfica Mobile-First

| Nível | Tamanho | Peso | Uso |
|---|---|---|---|
| Display / Hero | 32–40px | Bold 700 | Slogan, splash screen |
| H1 — Título | 24–28px | Bold 700 | Título de tela, seção principal |
| H2 — Subtítulo | 20px | SemiBold 600 | Categoria, subseção |
| Body Large | 16px | Regular 400 | Descrição de denúncia |
| Body Default | 14px | Regular 400 | Texto de interface geral |
| Label / Caption | 12px | Medium 500 | Metadado, timestamp, tag |
| Micro | 10–11px | Regular 400 | Aviso legal, tooltips |

---

## 3. Direção da Logo

### Tipo de Logo

Combinação (símbolo + wordmark) com versão standalone do símbolo para ícone de app.

### Conceito Visual

O símbolo é construído pela fusão de três ideias:

- Pino de mapa — localiza o problema na cidade
- Raio / seta — urgência, ação imediata, não espera
- Cluster de pontos — pressão coletiva, acúmulo de denúncias

O pino estilizado carrega internamente uma seta diagonal ascendente, que comunica tanto "problema identificado" quanto "situação que vai ser resolvida". A forma é sólida, sem ornamentos, pronta para funcionar em 16px (favicon) ou em outdoor.

### Estilo Visual

- Geométrico e sólido — sem gradientes no símbolo principal
- Peso visual consistente com a tipografia Inter Bold
- Ângulo de 45° na seta interna — dinamismo sem agitação
- Bordas levemente arredondadas — approachable, mas não infantil

### Variações da Logo

| Variação | Contexto | Especificação |
|---|---|---|
| Principal (Colorida) | Splash screen, sobre branco/claro | Símbolo laranja + wordmark azul-escuro |
| Invertida | Sobre fundos escuros, dark mode | Símbolo laranja + wordmark branco |
| Monocromática Escura | Impressão P&B, documentos | Símbolo + wordmark em #0D1B2A |
| Monocromática Clara | Fundos escuros, impressão invertida | Símbolo + wordmark em #FFFFFF |
| Símbolo Standalone | Ícone do app (iOS/Android), favicon | Apenas símbolo, fundo laranja arredondado |
| Horizontal Compacta | Header do app, stories | Símbolo pequeno + wordmark em linha |

### Zona de Proteção & Tamanho Mínimo

**Zona de proteção:** igual à altura da letra "B" do wordmark em todos os lados.

**Tamanho mínimo digital:** 32px de altura para a versão combinada / 16px para o símbolo standalone.

**Tamanho mínimo impresso:** 20mm de altura para a versão combinada.

### Passo a Passo para Criação da Logo

1. **Conceito visual**
   Esbociar o pino de mapa com seta diagonal interna. Testar proporções 1:1.2 (símbolo:wordmark).

2. **Tipografia alinhada**
   Aplicar Inter Bold para "BoraArrumar" e Inter ExtraBold para "!" — o ponto de exclamação recebe 10% mais peso visual.

3. **Construção do símbolo**
   Usar grid de 24x24 unidades. Pino ocupa 18x20u; seta interna parte do centro (12x12u) em 45°.

4. **Cores estratégicas**
   Símbolo: #E84C1D (Laranja Urgente). Wordmark: #0D1B2A (Azul-Escuro Noite). Fundo do ícone de app: #E84C1D.

5. **Contraste e legibilidade**
   Verificar ratio mínimo 4.5:1 (WCAG AA). Testar sobre fundo do Google Maps (cinza médio, verde, azul água).

6. **Testes de escala**
   Exportar em 16px, 32px, 64px, 128px, 512px. Verificar legibilidade do wordmark em todas as resoluções.

7. **Aplicações no produto**
   Ícone do app (fundo laranja + símbolo branco), splash screen (centralizado, fundo branco), marcadores no mapa (pino laranja com número de denúncias).

---

## 4. Paleta de Cores

### 4.1 Cor Primária

| Cor | Nome | HEX | Justificativa | Aplicação |
|---|---|---|---|---|
| 🟠 | Laranja Urgente | #E84C1D | Urgência sem agressividade. Cor de alerta e ação. Alta visibilidade sobre mapas. Associação cultural com energia nordestina. | CTA principal, símbolo da logo, marcadores no mapa, ícone do app, botões primários |

### 4.2 Cor Secundária

| Cor | Nome | HEX | Justificativa | Aplicação |
|---|---|---|---|---|
| 🔵 | Azul-Escuro Noite | #0D1B2A | Autoridade técnica sem ser governamental. Âncora visual para o laranja. Remete à cidade à noite — quando os problemas ficam mais visíveis. | Wordmark, textos de título, fundos de header no dark mode, cards de dados |

### 4.3 Cores Neutras

| Cor | Nome | HEX | Justificativa | Aplicação |
|---|---|---|---|---|
| ⬛ | Cinza Carvão | #3D3D3D | Leitura confortável. Substitui o preto puro, reduz fadiga visual. | Corpo de texto, descrições, metadados |
| ▪️ | Cinza Médio | #6E6E6E | Hierarquia visual — informação secundária sem desaparecer. | Timestamps, labels, texto auxiliar |
| ⬜ | Cinza Claro | #F2F2F2 | Fundo de cards e seções sem peso visual. | Backgrounds de listas, cards, separadores |
| ⬜ | Branco Puro | #FFFFFF | Base do light mode. Contraste máximo com primária e secundária. | Background principal, texto em fundos escuros |

### 4.4 Cores de Estado

| Cor | Nome | HEX | Justificativa | Aplicação |
|---|---|---|---|---|
| 🟢 | Verde Resolvido | #1BAB6B | Confirmação positiva. Problema encaminhado/resolvido. | Sucesso: confirmações, problema resolvido, badge de recompensa |
| 🟡 | Amarelo Pendente | #F5A623 | Atenção moderada. Processo em andamento. | Alerta: denúncia pendente, prazo próximo, aviso de sistema |
| 🔴 | Vermelho Crítico | #D0021B | Máxima urgência. Problema de risco ou erro. | Erro: falha de envio, denúncia rejeitada, dado inválido |
| 🔵 | Azul Informação | #1A73E8 | Neutralidade informativa. Sem urgência. | Informação: dicas, tutoriais, notificações neutras |

### 4.5 Comportamento em Light Mode e Dark Mode

| Token | Light Mode | Dark Mode |
|---|---|---|
| Background | #FFFFFF | #0D1B2A |
| Surface (cards) | #F2F2F2 | #1A2D40 |
| Texto principal | #3D3D3D | #F2F2F2 |
| Texto secundário | #6E6E6E | #A0AEC0 |
| Primária (ação) | #E84C1D | #E84C1D (mesma) |
| Bordas / Divisores | #DDDDDD | #2D4460 |
| Sombra de card | rgba(0,0,0,0.08) | rgba(0,0,0,0.40) |

> **Nota:** A cor primária #E84C1D mantém-se idêntica em ambos os modos — ela é âncora de identidade e não sofre adaptação. Em dark mode, o fundo escuro (#0D1B2A) eleva automaticamente o contraste do laranja, tornando os CTAs ainda mais impactantes.

---

## 5. Avaliação Estratégica do Mascote

### Veredito: Não — com ressalva estratégica

O BoraArrumar! não deve ter mascote no lançamento. A decisão é calculada, não por falta de criatividade.

### Por que não faz sentido agora

- Mascote humanizado desloca o foco: o herói da plataforma é o cidadão, não um personagem
- Risco de infantilização — exatamente o oposto do tom combativo e sério da denúncia cívica
- Apps de referência com mascote (ex: Duolingo, Clippy) têm jornadas lúdicas; denúncia urbana não é lúdica
- Mascote cria expectativa de resposta emocional — que o poder público raramente consegue honrar
- Dilui a identidade técnica e de dados que diferencia o BoraArrumar! de petições online comuns

### Quando reconsiderar

Se a plataforma evoluir para uma camada forte de gamificação com missões, rankings de bairro e recompensas frequentes — um ícone de identidade coletiva (não um personagem com rosto) pode ser introduzido. Exemplo: o símbolo do pino estilizado "ganha vida" em micro-animações sem se tornar personagem.

### Alternativa Recomendada: Identidade em Movimento

Em vez de mascote, o BoraArrumar! usa micro-interações com o símbolo da logo:

- Pino "chacoalha" quando nova denúncia é registrada na área
- Seta interna do símbolo vira loading indicator ao enviar
- Confete laranja ao completar missão ou receber recompensa

Isso cria identidade emocional sem infantilizar — o símbolo é o mascote funcional.

---

## 6. Diretrizes de Acessibilidade Visual

### 6.1 Tamanho Mínimo de Fonte

| Contexto | Mínimo | Recomendado |
|---|---|---|
| Corpo de texto | 14px | 16px — facilita leitura em deslocamento |
| Labels e captions | 11px | 12px — abaixo disso perda de legibilidade Inter |
| Botões e CTAs | 14px | 16px bold — área de toque mínima 44x44px |
| Dados no mapa | 10px | 11–12px Space Grotesk — fonte com numerais claros |
| Avisos legais | 10px | 10px aceitável se baixo contraste de cor |

### 6.2 Contraste (WCAG 2.1)

- Texto normal sobre fundo: mínimo 4.5:1 (WCAG AA)
- Texto grande (18px+) sobre fundo: mínimo 3:1
- Componentes de UI (bordas, ícones): mínimo 3:1
- Laranja #E84C1D sobre branco: ratio ~4.8:1 — aprovado AA ✓
- Azul-escuro #0D1B2A sobre branco: ratio ~18.1:1 — AAA ✓
- Texto branco sobre laranja #E84C1D: ratio ~4.8:1 — aprovado AA ✓
- **ATENÇÃO:** Texto cinza médio #6E6E6E sobre branco: ratio ~4.6:1 — aprovado AA ✓ — não usar abaixo de 14px

### 6.3 Leitura Rápida em Mobile

- Line-height mínimo: 1.5x o tamanho da fonte para texto de leitura
- Parágrafos máximos de 55–65 caracteres por linha em mobile
- Evitar blocos de texto acima de 3 linhas sem quebra visual
- Usar bullet points e números para listas — nunca texto corrido para instruções
- Contraste de peso: misturar Bold e Regular cria hierarquia sem cor

### 6.4 Uso de Cores para Alertas

Nunca usar cor como único indicador de estado — sempre acompanhar com ícone e/ou texto:

- **Sucesso:** ícone ✓ + fundo verde claro + texto "Denúncia enviada"
- **Alerta:** ícone ⚠ + fundo amarelo claro + texto "Aguardando confirmação"
- **Erro:** ícone ✕ + fundo vermelho claro + texto específico do erro
- **Info:** ícone ℹ + fundo azul claro + texto informativo

**Daltonismo:** os 4 estados usam cores distintas em hue (verde, amarelo, vermelho, azul) — nenhum par é confundível por deuteranopia ou protanopia. Verificar sempre com Sim Daltonism ou Color Oracle antes de release.

### 6.5 Área de Toque (Touch Target)

- Mínimo absoluto: 44x44px por elemento interativo (Apple HIG / Google MD)
- Recomendado: 48x48px para botões principais
- Marcadores no mapa: mínimo 32x32px com área de toque expandida de 44x44px via padding
- Espaçamento entre elementos clicáveis adjacentes: mínimo 8px

---

## 7. Aplicações da Identidade

### 7.1 Ícone do App

- Fundo: #E84C1D (laranja urgente), arredondamento iOS/Android padrão
- Símbolo: pino com seta, cor branca #FFFFFF
- Proporção do símbolo: 60% da área do ícone
- Exportar em: 1024x1024px (master), 512, 256, 192, 144, 96, 72, 48px

### 7.2 Splash Screen

- Fundo: #FFFFFF (light) / #0D1B2A (dark)
- Logo centralizada, variação principal colorida
- Tagline abaixo: "Cidade com defeito? Cobra!" — Inter Regular 16px, #6E6E6E
- Animação: símbolo faz drop (cai como pino sendo cravado no mapa) + wordmark aparece fade-in

### 7.3 Marcadores no Mapa

- **Marcador único:** pino laranja #E84C1D, número interno em branco Inter Bold 12px
- **Cluster pequeno (2–9):** pino maior, fundo laranja escurecido 10%, número interno
- **Cluster médio (10–49):** fundo âmbar #F5A623, borda laranja, número branco
- **Cluster grande (50+):** fundo vermelho #D0021B, borda grossa laranja, número branco Bold
- **Problema resolvido:** pino verde #1BAB6B com ícone ✓

### 7.4 Tom de Voz — Consistência com a Identidade Visual

A identidade visual e o tom de voz devem ser indissociáveis. Toda mensagem do BoraArrumar! segue:

- Verbos de ação no imperativo: "Registra", "Manda", "Cobra", "Acompanha"
- Linguagem nordestina sem caricatura — natural, não forçada
- Zero eufemismo para problemas: "Buraco", "Vazamento", "Lixo acumulado" — não "irregularidade"
- Celebrar o cidadão, não o governo: "Você que resolveu." — não "A prefeitura resolveu."

---

*BoraArrumar! © 2025 — Confidencial*