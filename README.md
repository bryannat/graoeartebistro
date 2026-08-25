# ☕ Grão & Arte Bistrô — Projeto & Prova Prática (Programação Web I)

Aplicação web desenvolvida para a avaliação da disciplina **Programação Web I**, turma **2º DSB**, realizada pelo aluno **Bryan Natallycio** e ministrada pelo **Prof. Carlos Alberto Torres Barbosa**.

O projeto consiste em uma interface visual completa, moderna, responsiva e acolhedora para uma cafeteria e bistrô de cafés especiais, pães de fermentação natural e confeitaria artesanal.

---

## 🚀 Tecnologias Utilizadas

- **[Next.js 14](https://nextjs.org/)** (App Router)
- **[React 18](https://react.dev/)**
- **[TypeScript](https://www.typescriptlang.org/)**
- **[Tailwind CSS](https://tailwindcss.com/)**

---

## 🎨 Recursos Visuais e Critérios Atendidos

De acordo com as diretrizes da avaliação:

1. **Estrutura e Navegação:**
   - **Navbar Fixa/Sticky**: Com logotipo, badges de status (*Aberto Agora*), links de navegação com rolagem suave e contador de sacola.
   - **Sidebar / Drawer Mobile**: Menu deslizante responsivo para celulares e tablets.
   - **Sidebar de Categorias no Cardápio**: Barra lateral interativa com contadores de itens e filtros por preferência (*Mais Pedidos, Vegano, Sem Açúcar*).

2. **Aspectos do Tailwind CSS Aplicados:**
   - **Cores & Paleta**: Tons acolhedores de café, âmbar, pedra (`stone`) e toques de verde esmeralda.
   - **Espaçamentos e Tipografia**: Classes `p-`, `m-`, `gap-`, `font-serif`, `leading-relaxed`, `tracking-tight`.
   - **Bordas & Sombras**: `rounded-2xl`, `rounded-3xl`, `shadow-md`, `shadow-xl`, `border-stone-200`.
   - **Flexbox & Grid**: Layouts em 12 colunas, alinhamentos flexíveis e grids responsivos (1 coluna no mobile, 2 em tablets e 3 a 4 no desktop).
   - **Efeitos Visuais**: Transições (`transition-all duration-300`), zoom em hover (`hover:scale-105`), elevação de cards (`hover:-translate-y-1.5`).
   - **Responsividade Total**: Totalmente adaptado para smartphones, tablets e desktops.

3. **Seções da Aplicação:**
   - ☕ **Navbar & Mobile Drawer**
   - 🌟 **Hero Section** com chamada visual e badges de pontuação Google 4.9★
   - 📊 **Métricas / Estatísticas** (+15k cafés servidos, padrão SCA 84+ pts)
   - 🎁 **Destaques & Combos Promocionais da Semana**
   - 📋 **Cardápio Completo com Sidebar de Categorias + Busca em Tempo Real**
   - 🌿 **Diferenciais & Valores da Casa** (Pet friendly, Grãos nobres, Wi-Fi 500MB)
   - 📖 **Nossa História & Origem dos Grãos**
   - 💬 **Depoimentos e Avaliações de Clientes**
   - 📍 **Horários de Atendimento, Comodidades & Localização em Limoeiro-PE**
   - 💌 **Newsletter com Cupom de Boas-Vindas (GRAO10)**
   - 🎓 **Footer Completo** com identificação da disciplina e turma 2º DSB.

---

## 📦 Como Rodar Localmente

1. Clone o repositório ou baixe os arquivos:
   ```bash
   git clone <URL_DO_SEU_REPOSITORIO>
   cd meu-projeto
   ```

2. Instale as dependências:
   ```bash
   npm install
   ```

3. Execute o servidor de desenvolvimento:
   ```bash
   npm run dev
   ```

4. Acesse no navegador:
   ```
   http://localhost:3000
   ```

---

## 🌐 Deploy na Vercel

1. Suba o código para seu repositório no **GitHub**.
2. Acesse [vercel.com](https://vercel.com) e faça login.
3. Clique em **Add New... > Project** e importe o repositório.
4. O framework Next.js será detectado automaticamente. Clique em **Deploy**.
5. Copie a URL gerada (ex: `https://grao-e-arte-bistro.vercel.app`).

---

## ✉️ Modelo de Envio da Prova

- **E-mail de Destino:** `carlos.apbarbosa@adm.educacao.pe.gov.br`
- **Assunto:** `Prova Programação Web I - [2º DSB - SEU NOME COMPLETO]`
- **Corpo do e-mail:**
  ```text
  • Endereço da Aplicação (Vercel): [Seu link da Vercel gerado]
  • Endereço do Projeto (Código-fonte): [Link do seu repositório no GitHub ou Google Drive]
  • Data de Entrega: 25/08/2026
  ```
