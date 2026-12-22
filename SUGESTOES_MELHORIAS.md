# Sugestões de Mudanças e Aprimoramentos — Buscador Bíblico Ministério 50+

**Versão de referência:** `1.4.0`  
**Data:** 22/12/2026  

Este documento reúne sugestões priorizadas para evoluir a experiência de uso, a confiabilidade técnica, a organização do código e os recursos de estudo do aplicativo.

---

## 1. Prioridade Alta

### 1.1 Unificar a identidade visual entre as páginas
- **Situação atual:** `index.html` usa paleta azul (`#1e4b85`) e controla temas com `data-theme` na tag `<html>`, enquanto `chat.html` usa paleta verde (`#2F6F4E`) e controla temas com classes (`theme-sepia` / `theme-dark`) no `<body>`.
- **O que mudar:** criar uma folha de estilos compartilhada (ou variáveis CSS idênticas) para cores, tipografia, cabeçalho, rodapé, botões e modos de tema (claro, sépia e escuro), utilizando o mesmo atributo `data-theme`.
- **Benefício:** transição visual mais coesa entre a leitura bíblica e a página de pesquisa no ChatGPT, além de facilitar futuras alterações de design.
- **Esforço estimado:** baixo a médio.

### 1.2 Garantir funcionamento offline e independência de CDN externo (PWA)
- **Situação atual:** os textos bíblicos (ACF, NVI e AA) são baixados de um repositório externo no GitHub na primeira visita e salvos no IndexedDB. Se o link mudar, sair do ar ou o usuário abrir o app sem internet pela primeira vez, a leitura falha.
- **O que mudar:**
  - Hospedar ou embutir localmente os arquivos JSON das versões bíblicas (ou manter um fallback local).
  - Adicionar `manifest.json`, ícones e Service Worker para tornar o aplicativo instalável como PWA (app no celular/computador) e funcional offline.
- **Benefício:** carregamento mais rápido, estabilidade garantida a longo prazo e acesso mesmo sem conexão.
- **Esforço estimado:** médio.

### 1.3 Definir e limpar o backend não utilizado
- **Situação atual:** a página `chat.html` envia perguntas exclusivamente para o link externo do ChatGPT (`https://chatgpt.com/g/g-68ab53c1ba608191b04a4fb8d5f1a74d-igreja-batista-redencao`), mas o `server.js` ainda mantém a rota `POST /api/chat` e o `package.json` inclui `@google/genai`.
- **O que mudar:**
  - Se o uso exclusivo do link externo for definitivo, remover a rota `/api/chat` e a dependência `@google/genai` (reduzindo manutenção e superfície de ataque).
  - Se houver plano de reativar pesquisa integrada no futuro, documentar a decisão e manter validação de limites/taxa de requisições (*rate limit*).
- **Benefício:** projeto mais enxuto, seguro e simples de manter.
- **Esforço estimado:** baixo.

---

## 2. Prioridade Média

### 2.1 Comparação de traduções lado a lado (ACF × NVI × AA)
- **Situação atual:** o usuário lê apenas uma versão por vez e precisa alternar no seletor superior para comparar o texto.
- **O que mudar:** adicionar opção de visualização paralela (por versículo ou capítulo) exibindo duas ou três versões simultaneamente com destaque visual para diferenças de palavras.
- **Benefício:** enriquece muito o estudo bíblico e a compreensão de passagens difíceis.
- **Esforço estimado:** médio.

### 2.2 Recursos de estudo pessoal (favoritos, anotações e histórico)
- **Situação atual:** apenas preferências (tema, tamanho da fonte, negrito, buscador oculto) e as últimas 5 perguntas do `chat.html` ficam salvos.
- **O que mudar:**
  - Permitir marcar versículos como favoritos e aplicar cores de grifo.
  - Adicionar campo de anotações pessoais vinculadas a versículos ou capítulos.
  - Registrar histórico de capítulos lidos recentemente e um botão *"Continuar leitura"*.
  - Oferecer exportação/importação em JSON (ou sincronização em nuvem com login, se desejado no futuro).
- **Benefício:** transforma o app de leitor/buscador em caderno completo de estudo bíblico.
- **Esforço estimado:** médio a alto.

### 2.3 Melhorias de usabilidade móvel e acessibilidade
- **Situação atual:** capítulos longos (como Salmos 119) exigem bastante rolagem manual no celular, e a troca entre capítulos depende dos botões de navegação.
- **O que mudar:**
  - Adicionar botão flutuante *"Voltar ao topo"* ao rolar capítulos ou listas longas de resultados.
  - Permitir troca de capítulo por gesto de deslizar (swipe lateral) em telas sensíveis ao toque.
  - Melhorar atalhos de teclado e suporte a leitores de tela (`aria-live` para avisos de busca, `aria-pressed` no botão de negrito e foco automático ao abrir modais/menus).
  - Adicionar opção de escolha de família tipográfica (serifada para leitura longa vs. sem serifa) e espaçamento entre linhas, muito útil para o público 50+.
- **Benefício:** leitura mais confortável em celulares e maior inclusão para leitores com baixa visão.
- **Esforço estimado:** baixo a médio.

### 2.4 Evoluções na busca textual e comparação AT × NT
- **Situação atual:** a busca já indexa todos os versículos em memória e compara frequência AT × NT com rapidez.
- **O que mudar:**
  - Salvar o índice já normalizado no IndexedDB para deixar o carregamento instantâneo mesmo na primeira busca após recarregar a página.
  - Incluir busca por prefixo/radical (ex.: pesquisar `perdo` para achar *perdoar*, *perdão*, *perdoou*).
  - Permitir excluir termos (operador `-palavra`, ex.: `amor -mundo`) e combinar filtros de livro/grupo (Pentateuco, Evangelhos, Cartas Paulinas etc.).
  - Permitir exportar o resultado de uma busca ou comparação AT × NT em texto simples ou impressão formatada.
  - Adicionar gráfico simples de distribuição por livro nas buscas (ex.: ver rapidamente onde mais aparece uma palavra ao longo da Bíblia).
- **Benefício:** pesquisa ainda mais precisa para sermões, estudos bíblicos e pesquisas temáticas.
- **Esforço estimado:** médio.

---

## 3. Prioridade Baixa (Organização e Qualidade Técnica)

### 3.1 Modularizar o código de `index.html` e `chat.html`
- **Situação atual:** `index.html` concentra mais de 4.300 linhas (HTML, CSS e JavaScript juntos) e `chat.html` mais de 1.200 linhas.
- **O que mudar:** separar estilos (`/css/theme.css`, `/css/app.css`) e scripts (`/js/bible-data.js`, `/js/search-engine.js`, `/js/diff-at-nt.js`, `/js/ui.js`), atualizando a lista de arquivos permitidos (`PUBLIC_FILES`) no `server.js`.
- **Benefício:** manutenção mais rápida, menor chance de regressões e reaproveitamento de código entre as páginas.
- **Esforço estimado:** médio.

### 3.2 Automatizar testes de regressão
- **Situação atual:** o script `lint` verifica sintaxe JS em `server.js`, `index.html` e `chat.html`, mas testes funcionais ainda são executados manualmente.
- **O que mudar:** criar um script `npm test` cobrindo:
  - Reconhecimento de referências bíblicas (incluindo acentos como *Jó × João*, ordinais como *1 Coríntios*, vírgula/ponto e intervalos invertidos).
  - Regras de busca (frase, palavra exata, acentos, maiúsculas/minúsculas e destaque seguro contra XSS).
  - Cálculo de diferenças vocabulares AT × NT.
  - Verificação das rotas públicas permitidas e bloqueio de arquivos internos no `server.js`.
- **Benefício:** confiança total ao lançar novas versões sem quebrar recursos antigos.
- **Esforço estimado:** baixo.

### 3.3 Padronizar versionamento e registro de mudanças
- **Situação atual:** a versão precisa ser atualizada manualmente em `package.json`, cabeçalho e rodapé de `index.html` e `chat.html`.
- **O que mudar:** manter um `CHANGELOG.md` com o histórico de cada versão e, opcionalmente, ler a versão de uma fonte única no servidor (ex.: rota `/api/version` ou script de sincronização automática).
- **Benefício:** evita divergência de número de versão entre arquivos.
- **Esforço estimado:** baixo.

---

## 4. Roteiro Sugerido por Fases

- **Fase 1 — Acabamento e consistência (curto prazo)**
  - [ ] Unificar identidade visual e tema (`data-theme`) entre `index.html` e `chat.html`.
  - [ ] Decidir sobre a remoção da rota `/api/chat` e da dependência `@google/genai`.
  - [ ] Adicionar botão *"Voltar ao topo"*, ajuste de espaçamento de linha e escolha de fonte.
  - [ ] Criar `npm test` para validar referências, busca, AT × NT e segurança de rotas.

- **Fase 2 — Estabilidade e offline (médio prazo)**
  - [ ] Embutir/espelhar os JSONs das versões bíblicas localmente.
  - [ ] Implementar Service Worker e `manifest.json` (PWA instalável).
  - [ ] Persistir o índice normalizado de busca no IndexedDB.

- **Fase 3 — Recursos avançados de estudo (médio/longo prazo)**
  - [ ] Favoritos, grifos, anotações e histórico *"Continuar leitura"*.
  - [ ] Comparação de traduções lado a lado (ACF × NVI × AA).
  - [ ] Filtros por divisão bíblica (Pentateuco, Salmos/Sapienciais, Evangelhos, Epístolas etc.), operador de exclusão (`-termo`) e exportação/impressão de resultados.
  - [ ] Modularização dos arquivos CSS e JS fora dos HTMLs únicos.

---

## Observação de Segurança
Ao adicionar novos arquivos públicos (como `css/`, `js/`, `manifest.json`, `sw.js` ou JSONs bíblicos), lembre-se de liberá-los explicitamente na lista `PUBLIC_FILES` do `server.js` — mantendo bloqueados arquivos internos como `package.json`, `server.js`, `metadata.json`, `.env*` e este documento.
