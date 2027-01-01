# 🏛️ Odisseia VR — Museus e Sítios Arqueológicos

> **Experiência imersiva em Realidade Virtual (RV) voltada ao ensino de História, permitindo a exploração guiada de museus e sítios arqueológicos em ambiente 360° para Meta Quest 2.**

> **Status do repositório:** versão histórica do projeto (fase inicial de visitas virtuais a museus e sítios arqueológicos), mantida como registro da arquitetura apresentada no artigo científico publicado no **WIE / CBIE 2026**.  
> O desenvolvimento evolutivo do projeto seguiu em um repositório separado: [AlmirCesar8/OdisseiaVR-IG](https://github.com/AlmirCesar8/OdisseiaVR-IG).

---

## 📌 Sobre o Projeto

Este repositório documenta a versão original do **Odisseia VR**, desenvolvida no âmbito do **Grupo de Pesquisa em Informática Aplicada (GPIA)** do Instituto Federal de São Paulo (IFSP – Campus São Paulo).

O objetivo desta etapa foi criar uma aplicação educacional em Realidade Virtual capaz de apoiar aulas de História como recurso pedagógico complementar, rompendo barreiras geográficas e aproximando estudantes de acervos culturais, museus e sítios arqueológicos por meio da imersão em cenários panorâmicos 360° e quizzes interativos.

---

## 🚀 Funcionalidades desta Versão

- **Tour Virtual 360° em RV:** exploração imersiva de ambientes panorâmicos (imagens obtidas via *Google Street View* com critérios de iluminação, nitidez e ponto de captura) no Meta Quest 2.
- **Lobby Interativo:** ambiente virtual central onde o participante visualiza instruções gerais e escolhe livremente a localidade desejada utilizando os controles do headset.
- **Quizzes Interativos (Gamificação):** 5 perguntas de múltipla escolha (com 3 alternativas) por localidade, abordando aspectos histórico-culturais e curiosidades. Os quizzes contam com *feedbacks* visuais e sonoros imediatos para estimular a participação ativa e direcionar a atenção visual do estudante aos elementos do cenário.
- **Trilha Sonora Cultural:** ambientação sonora personalizada, inspirada nas culturas locais de cada monumento e gerada com auxílio de Inteligência Artificial (IA).
- **Gerenciamento de Tour (`TourManager`):** estrutura central responsável por controlar o fluxo da visita virtual, a transição entre as etapas do percurso e o retorno ao lobby principal a qualquer momento.
- **Suporte a Vídeos Integrado (em estágio de transição):** a lógica do `TourManager` está preparada para reprodução de vídeos durante o tour.
  - *Observação técnica conhecida:* nesta versão, há uma limitação de fluxo em que os **vídeos precisam ser reproduzidos antes da exibição das imagens panorâmicas**, o que motivou o congelamento desta branch/repositório para posterior adaptação nas próximas iterações do projeto.

---

## 📍 Localidades Exploradas

O tour virtual foi dividido em dois grandes grupos, totalizando 6 patrimônios históricos e culturais:

**Sítios Arqueológicos**
1. **Coliseu** (Itália)
2. **Acrópole de Atenas** (Grécia)
3. **Machu Picchu** (Peru)

**Museus**
4. **Museu do Louvre** (França)
5. **Galleria dell’Accademia** (Itália)
6. **Museu do Ipiranga** (Brasil)

---

## 📊 Resultados da Avaliação em Campo

A aplicação foi avaliada em oficinas com **60 estudantes do 6º ano do Ensino Fundamental II**, utilizando triangulação de dados (questionários pré e pós-experiência e observação direta):

- **84%** dos estudantes nunca haviam visitado um museu ou ambiente histórico de forma virtual antes da atividade.
- **87%** afirmaram ter se sentido *"muito imersos"* ou *"imersos"* durante a experiência em RV.
- **82%** classificaram a atividade como muito interessante.
- **Destaques apontados pelos alunos:** exploração dos lugares (**35%**), uso dos óculos de RV (**35%**) e visualização em 360° (**29%**).

---

## 🛠️ Tecnologias Utilizadas

- **Engine:** Unity (`6000f`)
- **Linguagem:** C#
- **Framework XR:** XR Interaction Toolkit
- **Plataforma-alvo:** Meta Quest 2 (testes via *sideloading* em Modo Desenvolvedor)
- **Mídia 360°:** Google Street View

---

## 📄 Publicação Científica

A concepção, a proposta pedagógica, a arquitetura e a avaliação desta versão do projeto estão descritas no artigo:

- **Título:** *Realidade Virtual no Ensino de História: Aplicação de uma Experiência Imersiva em Museus e Sítios Arqueológicos*
- **Autores:** Ana Maria F. B. Santos, Almir C. da Silva Filho, Daniela S. Santana e Leonardo A. M. de Lima (IFSP – Campus São Paulo)
- **Evento / Anais:** XXXII Workshop de Informática na Escola (WIE / CBIE 2026)
- **DOI:** [10.5753/wie.2026.28035](https://doi.org/10.5753/wie.2026.28035)

---

## 👥 Equipe e Instituição

- **Ana Maria Fausta Bonfim Santos** — *Instituto Federal de São Paulo (IFSP – Campus São Paulo)*
- **Almir César da Silva Filho** — *Instituto Federal de São Paulo (IFSP – Campus São Paulo)*
- **Profª. Dra. Daniela dos Santos Santana** — *Docente e Orientadora (IFSP – Campus São Paulo)*
- **Prof. Leonardo A. M. de Lima** — *Docente e Orientador (IFSP – Campus São Paulo)*
