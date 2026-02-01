AppMercado 🛒
O AppMercado é uma aplicação mobile moderna focada na gestão de listas de compras e visualização de produtos. Desenvolvido com Ionic e Vue.js, o projeto oferece uma interface fluida e componentes otimizados para dispositivos móveis.

🚀 Tecnologias Utilizadas
Este projeto foi construído com as seguintes tecnologias:

Framework: Ionic (v7.0.0+)

Linguagem: TypeScript

Engine de Interface: Vue.js (v3.2.0+)

Build Tool: Vite

Integração Nativa: Capacitor

Testes: Cypress e Vitest

🛠️ Funcionalidades Identificadas
Com base no código atual, a aplicação inclui:

Ecrã de Início Personalizado: Interface de boas-vindas com a marca "AppMercado".

Barra de Pesquisa: Componente para filtragem de itens ou produtos.

Gestão de Itens: Listagem visual de produtos com categorias e preços.

Carrinho/Checkout: Interface preparada para adicionar itens e finalizar compras.

📦 Como Instalar e Rodar
Siga os passos abaixo para configurar o projeto no seu ambiente local:

Clone o repositório:

Bash
git clone https://github.com/SEU_UTILIZADOR/NOME_DO_REPOSITORIO.git
cd mobile
Instale as dependências:

Bash
npm install
Inicie o servidor de desenvolvimento:

Bash
npm run dev
📱 Execução em Dispositivos Móveis
O projeto já está configurado com o Capacitor para suporte a Android e iOS.

Bash
# Para preparar o projeto
npm run build
npx cap sync

# Para abrir no Android Studio
npx cap open android