<div align="center">

  <h1>📓 NotebookLM na DIO — Curadoria de Conhecimento & Trilha JavaScript</h1>
  <p><strong>Base de conhecimento personalizada com Google NotebookLM para estruturação de estudos autodidatas e engenharia de prompts.</strong></p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Status-Concluído-1D4ED8?style=for-the-badge" alt="Status"/>
    <img src="https://img.shields.io/badge/Tool-Google%20NotebookLM-0369A1?style=for-the-badge&logo=google&logoColor=white" alt="NotebookLM"/>
    <img src="https://img.shields.io/badge/Focus-JavaScript%20%26%20IA-1E3A8A?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
    <img src="https://img.shields.io/badge/Bootcamp-DIO.me-0F172A?style=for-the-badge" alt="DIO"/>
  </p>

  <p>
    <a href="https://notebook.google.com/notebook/d28ad84b-5163-4f66-8498-11074d652c51">
      <img src="https://img.shields.io/badge/Acessar_Notebook_no_Google_NotebookLM-1D4ED8?style=for-the-badge&logo=google&logoColor=white" alt="Acessar Notebook"/>
    </a>
  </p>

</div>

---

## 📌 Sobre o Projeto

Este repositório documenta o laboratório prático desenvolvido na **DIO (Digital Innovation One)** explorando o **Google NotebookLM** como ferramenta de curadoria, síntese e retenção de conhecimento técnico.

O objetivo foi validar a capacidade de modelos baseados em fontes (*Grounded AI*) de transformar documentações oficiais, cursos gratuitos e vídeos selecionados manualmente em uma **trilha estruturada de evolução em JavaScript (do zero ao nível sênior)**, reduzindo alucinações e focando em ensino gratuito e portável.

---

## 🎯 Objetivos do Laboratório

- **Curadoria de Fontes Confiáveis:** Alimentar o modelo exclusivamente com referências técnicas verificadas para iniciar uma trilha estruturada em JavaScript e ecossistema web.
- **Engenharia de Prompts Acadêmica:** Testar validações teóricas, sínteses técnicas profundas e geração de planos de estudo lineares orientados a portfólio.
- **Exploração de IA Generativa:** Compreender na prática como bases de conhecimento personalizadas operam na organização de estudos universitários e técnicos.

---

## 📚 Fontes Curadas (Base de Conhecimento)

Além de documentações oficiais (como **MDN Web Docs** e guias **OWASP**) adicionadas via recurso de pesquisa integrada do NotebookLM, as fontes iniciais selecionadas manualmente foram:

- 🎥 **Curso em Vídeo (Gustavo Guanabara):** [Playlist Completa de JavaScript](https://www.youtube.com/watch?v=1-w1RfGIov4&list=PLHz_AreHm4dlsK3Nr9GVvXCbpQyHQl1o1)
- 🎥 **Introdução e Fundamentos JS:** [Aula de Referência no YouTube](https://www.youtube.com/watch?v=kPMvJ_ORWoY)
- 💻 **freeCodeCamp:** [Currículo Interativo de JavaScript (v9)](https://www.freecodecamp.org/learn/javascript-v9/)
- 📖 **W3Schools:** [Documentação e Exemplos Práticos de JavaScript](https://www.w3schools.com/js/)

---

## 🧪 Prompts Aplicados & Resultados Gerados

Os experimentos abaixo foram conduzidos em três etapas progressivas: **validação de contexto histórico**, **síntese técnica de nível sênior** e **geração de trilha completa de aprendizado**.

### 1️⃣ Teste Teórico e Contexto Histórico

> **Prompt:** *"Vamos começar com um teste teórico sobre a temática lecionada com os links. Quando surgiu esse tema, porque e qual a importância histórica e prática dele até os dias de hoje? Exemplifique, se necessário."*

<details>
<summary><strong>📄 Clique para expandir a resposta gerada pelo NotebookLM</strong></summary>
<br/>

O tema central abordado nos links é a **linguagem de programação JavaScript**, abrangendo desde seus fundamentos históricos até sua evolução técnica e prática, incluindo o ecossistema de frameworks e o desenvolvimento full-stack atual.

#### 1. Quando surgiu o JavaScript?
O JavaScript surgiu em **maio de 1995**, criado por **Brendan Eich** enquanto ele trabalhava na Netscape. O protótipo inicial, desenvolvido em apenas **10 dias**, recebeu o nome de "Mocha", mudando depois para "LiveScript" e, finalmente, para "JavaScript" em dezembro do mesmo ano.

#### 2. Por que ele foi criado?
- **Interatividade no Navegador:** O fundador da Netscape, Marc Andreessen, queria expandir as capacidades do navegador Mosaic adicionando elementos dinâmicos.
- **Acessibilidade:** Diferente de linguagens complexas como Java, o JavaScript foi concebido como uma "pequena linguagem" de script, simples o suficiente para designers e desenvolvedores iniciantes.
- **Complemento ao Java:** Na época, a Netscape e a Sun Microsystems formaram uma parceria para integrar o Java ao navegador, cabendo ao JavaScript atuar nas tarefas dinâmicas do lado do cliente.

#### 3. Qual a importância histórica do JavaScript?
- **Padronização (1997):** Padronizado sob o nome **ECMAScript**, garantindo consistência entre diferentes navegadores.
- **O Ponto de Virada — AJAX (2005):** Permitiu carregar dados de forma assíncrona sem recarregar a página inteira, dando origem às interfaces web modernas.

#### 4. Qual a importância prática até os dias de hoje?
- **Ubiquidade:** Utilizado pela grande maioria dos sites para programação *client-side*.
- **Desenvolvimento Full-Stack (Node.js):** Criado em 2009, permitiu que o JavaScript rodasse em servidores, unificando a linguagem entre front-end e back-end.
- **Ecossistema NPM & Frameworks:** Acesso ao maior ecossistema de pacotes open-source do mundo, sustentando ferramentas como **React, Vue e Angular**.
- **Evolução Contínua:** Adoção massiva de **TypeScript** e avanços da especificação **ECMAScript (ES2026)**.

#### Exemplos Práticos
- **Interação do Usuário:** Carrosséis e sliders de imagens controlados via manipulação do DOM.
- **Serviços Web:** APIs REST construídas com **Express** conectando bancos de dados relacionais (como PostgreSQL) a interfaces web.
- **Segurança:** Uso de guias como o **OWASP WSTG** para mitigar falhas como XSS e injeção de código.

</details>

---

### 2️⃣ Síntese Técnica de Nível Sênior (Runtime, Concorrência & ES2026)

> **Prompt:** *"Desejo que realize um resumo completo das principais funções de códigos no JavaScript. Resuma e explique tudo o que um programador sênior deverá saber para dominar os principais comandos e códigos da linguagem."*

<details>
<summary><strong>📄 Clique para expandir a resposta gerada pelo NotebookLM</strong></summary>
<br/>

Para dominar o JavaScript em nível sênior, o profissional deve compreender não apenas a sintaxe da linguagem, mas também os mecanismos de tempo de execução (*runtime*), as estruturas de concorrência e a arquitetura do ecossistema moderno.

#### 1. Declaração, Escopo e Tipagem Dinâmica
- **`var`:** Escopo global ou de função, sujeito a *hoisting*.
- **`let`:** Escopo estrito de bloco.
- **`const`:** Constante de escopo de bloco sem permissão de reatribuição.
- **Coerção Implícita:** Atenção ao operador `+` (`'5' + 5 === '55'`), exigindo conversões explícitas (`Number()`, `parseInt()`) e uso de métodos iterativos como `forEach()`, `map()` e `filter()`.

#### 2. Paradigmas de Funções e Callbacks
```javascript
// Função Tradicional
function quadrado(num) {
  return num * num;
}

// Função Anônima
const quadradoAnon = function(num) {
  return num * num;
};

// Arrow Function (sem contexto próprio de 'this')
const quadradoArrow = num => num * num;

```

* **Callbacks:** Funções passadas como argumentos para outras funções, base para eventos e fluxos assíncronos.

#### 3. Modelo de Concorrência e Event Loop

O *runtime* do JavaScript opera em *single-thread* baseado em três pilares:

* **Call Stack (Pilha de Chamadas):** Estrutura LIFO que empilha contextos de execução (onde nascem as *Closures*).
* **Heap (Acervo):** Região de memória não estruturada onde objetos são alocados.
* **Callback Queue (Fila de Mensagens):** Fila ordenada de callbacks aguardando execução.
* **Event Loop:** Monitora quando a *Stack* esvazia para despachar o próximo item da *Queue* (*Run-to-completion* e *Non-blocking I/O*). O atraso de `setTimeout(fn, delay)` define o tempo **mínimo** de espera na fila, não um prazo exato.

#### 4. Gerenciamento de Fluxos Assíncronos

* **Promises:** Tratamento estruturado via `.then()` e `.catch()`.
* **Async / Await:** Açúcar sintático sobre Promises que torna o fluxo assíncrono linear e legível.

#### 5. Evolução Moderna: TypeScript & ES2026

* **TypeScript:** Tipagem estática, interfaces e generics validados em tempo de compilação e apagados no *runtime*.
* **Recursos ES2026:** **API `Temporal**` (substituindo `Date`), **`using`** (`Symbol.dispose` para gerenciamento determinístico de recursos), **`Math.sumPrecise`**, **`Array.fromAsync`**, melhorias em **`JSON.parse`** para `BigInt` e **`import defer`**.

---

### 3️⃣ Trilha Linear de Desenvolvimento (Do Zero ao Sênior)

> **Prompt (após expansão de fontes acadêmicas):** *"Agora, utilizando todo conhecimento fornecido na linguagem e levando em conta tudo o que deve ser aprendido para se tornar um desenvolvedor sênior em JavaScript, utilize-se de formações, certificações e projetos práticos e monte uma 'trilha' que possua linearmente o desenvolvimento dessas competências e que sejam soma ao currículo portável e de repositórios. Nessa trilha, pode incluir dicas, projetos práticos que considere úteis e diferentes cursos. Priorize sempre o ensino gratuito e autodidata."*

#### 🚀 FASE 1: Fundações Sólidas (HTML, CSS e Lógica)

* **Competências:** HTML semântico, CSS Box Model, Flexbox, CSS Grid e lógica de programação.
* **Fontes Gratuitas:** Curso de JavaScript do Gustavo Guanabara (Curso em Vídeo) e MDN Web Docs.
* **Projetos para Portfólio:** *Hello World Interativo*, *Seletor de Cores Dinâmico* e *Contador Numérico* com conversão explícita (`parseInt()`).

#### 💻 FASE 2: Domínio do Core JavaScript (DOM & APIs)

* **Competências:** Manipulação de DOM, eventos, `classList`, métodos de array (`map`, `filter`, `forEach`), `Promises` e `fetch()`.
* **Fontes Gratuitas:** Certificação de JavaScript do **freeCodeCamp** e módulos iniciais do **Coddy Tech**.
* **Projetos para Portfólio:** *Relógio Digital* (`setInterval`), *Slider de Imagens Dinâmico*, *Conversor HTML para PDF* (`html2pdf.js`), *App de Consulta Climática* (OpenWeather API) e *Quadro Kanban Interativo* (HTML5 Drag & Drop).

#### ⚙️ FASE 3: Engenharia de Runtime & JavaScript Avançado

* **Competências:** Arquitetura do Event Loop (*Stack*, *Heap*, *Queue*), *Non-blocking I/O*, *Closures* e execução assíncrona.
* **Fontes Gratuitas:** Documentação oficial MDN (*Modelo de Concorrência e Event Loop*).
* **Projetos para Portfólio:** *Quadro Canvas de Desenho (Paint JS)* rastreando eventos de mouse e renderização 2D via API `<canvas>`.

#### 🖥️ FASE 4: Engenharia de Back-End, Bancos de Dados e Segurança

* **Competências:** Node.js, APIs RESTful com Express, middlewares, PostgreSQL (Sequelize ORM), MongoDB, autenticação JWT, CORS e segurança baseada no guia **OWASP WSTG**.
* **Fontes Gratuitas:** Trilha Full Stack JavaScript (Elevify) e *OWASP Web Security Testing Guide*.
* **Projetos para Portfólio:** *Pet App API* — servidor RESTful em Express + PostgreSQL com relacionamentos (`hasMany` / `belongsTo`), tratamento centralizado de erros e CORS configurado.

#### 🏗️ FASE 5: Frameworks Modernos, TypeScript e Arquitetura Corporativa

* **Competências:** TypeScript (interfaces, generics), React, Next.js, *Clean Architecture*, *DDD (Domain-Driven Design)* e injeção de dependência.
* **Fontes Gratuitas:** Curso FullStack JS/TS (Plataforma Cursa) e certificação TypeScript (Coddy Tech).
* **Projetos para Portfólio:** *Application Full Stack em Next.js + TypeScript* aplicando arquitetura em camadas desacopladas e padrão de repositórios.

---

## 📊 Avaliação Técnica do Modelo & Resultados

Com a base de conhecimento treinada a partir dos links selecionados e das documentações complementares, o notebook demonstrou alta precisão na síntese e organização do conteúdo de JavaScript:

### ✅ Pontos Positivos (Resultados Bem-Sucedidos)

* **Domínio Estrutural e Precedência:** Apresentou com clareza variáveis, condicionais, laços de repetição e estruturas da linguagem, respeitando a ordem lógica de aprendizado.
* **Curadoria Orientada à Formação:** Estruturou guias de estudo inteiramente ancorados nas trilhas e certificações gratuitas fornecidas.
* **Planejamento Progressivo:** Montou roteiros semanais e por fases escalando desde os fundamentos básicos até tópicos técnicos de nível sênior.

### ⚠️ Dificuldades & Pontos de Atenção

* **Especificidade na Engenharia de Prompts:** Exigiu instruções detalhadas e bem delimitadas para extrair o máximo do potencial da linguagem natural — o que, em contrapartida, garantiu respostas de depuração (*troubleshooting*) bastante precisas.
* **Formatação de Saída:** As respostas geradas pelo modelo foram propositalmente mantidas em formato generalista para posterior adaptação e estruturação em Markdown.

### 🔗 Acesso Direto ao Notebook

* **NotebookLM Público:** [Abrir Notebook de JavaScript no Google NotebookLM](https://notebook.google.com/notebook/d28ad84b-5163-4f66-8498-11074d652c51)

---

## 👨‍💻 Autor & Suporte

Desenvolvido por **Angelo Gonçalves (`@clangsdev`)** — Estudante de Análise e Desenvolvimento de Sistemas (IFS)

*Caso tenha dúvidas ou interesse em explorar o modelo e os prompts utilizados, fique à vontade para entrar em contato:*

* 📸 **Instagram:** [@clangsdev](https://www.google.com/search?q=https://instagram.com/clangsdev)
* 🐙 **GitHub:** [@angelogoncalves12](https://github.com/angelogoncalves12)
* 💼 **LinkedIn:** [Angelo Gonçalves](https://www.linkedin.com/in/angelogoncalves12)
