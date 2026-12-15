# 🎮 IPlay: recomendação de jogos

Aplicação web que **sugere jogos com base no perfil do usuário**. O usuário responde a um quiz e recebe recomendações personalizadas. Ele também pode ver os detalhes de cada jogo e montar a sua lista de favoritos.

## Funcionalidades

- Cadastro e login com **autenticação JWT**, com rotas privadas protegidas
- Quiz de preferências, que pode ser refeito a qualquer momento
- Recomendações geradas a partir do último quiz respondido
- Página de detalhes do jogo e lista de **favoritos** (adicionar e remover)
- Perfil do usuário com upload de foto

## Tecnologias

React 19 · TypeScript · Vite · React Router 7 · Axios · jwt-decode · lucide-react

A API do back-end fica hospedada no **Azure App Service**.

## Como rodar

```bash
git clone https://github.com/GuihCFerreira/PI_6_Semestre_Web.git
cd PI_6_Semestre_Web/frontend
npm install
npm run dev        # http://localhost:5173
```

## Equipe

Projeto Integrador do 6º semestre de DSM (FATEC Franca), feito por Cayk Andrade Magnani, Gabriel Rodrigues Bolonha Santos, Guilherme de Carvalho Ferreira e Lucas Gean dos Santos.
