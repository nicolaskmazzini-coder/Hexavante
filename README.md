# Hexavante

Plataforma educacional com videoaulas, simulados no estilo ENEM e gamificação, para estudar, praticar e subir de nível.

🔗 **Site:** [hexavante.com.br](https://hexavante.com.br) · **Aplicação:** [app.hexavante.com.br](https://app.hexavante.com.br)

![Página inicial do Hexavante](imagens/site.png)

## Funcionalidades

| Área | O que oferece |
|---|---|
| 🎓 Cursos | Catálogo moderado, módulos, aulas em vídeo e acompanhamento de progresso |
| 📝 Simulados | Questões objetivas e dissertativas, cronômetro e histórico de tentativas |
| 🎮 Gamificação | XP, níveis, moedas, conquistas, ranking por temporada e loja de itens |
| 🎖️ Certificados | Emissão em PDF com código de verificação |
| 💬 Comunidade | Perfis, salas ao vivo com chat e mensagens |
| 💳 Pagamentos | Moedas e assinatura via Mercado Pago |
| 🔐 Segurança | Verificação em duas etapas por e-mail, controle de dispositivos e login com Google ou Discord |

## Plataformas

| Parte | Tecnologias |
|---|---|
| API | Fastify, TypeScript, Prisma, MariaDB, Redis |
| Web e painel de moderação | Next.js, React, TypeScript, Tailwind CSS |
| Desktop | Electron, React, Vite |
| Mobile | React Native, Expo |
| Infraestrutura | Docker, Nginx |

## Arquitetura

```mermaid
flowchart LR
    W[Web] --> API
    D[Desktop] --> API
    M[Mobile] --> API
    P[Painel de moderação] --> API
    API[API] --> DB[(Banco de dados)]
    API --> C[(Cache)]
```

## Telas

### Painel do aluno
Plano de estudos do dia, próximos passos, XP, nível e moedas.

![Painel do aluno](imagens/painel.png)

### Cursos
Catálogo com busca, filtros por nível e categoria.

![Catálogo de cursos](imagens/cursos.png)

### Ranking por ligas
Temporadas mensais nas ligas Bronze, Prata e Ouro.

![Ranking por ligas](imagens/ranking.png)

### Estatísticas
Perfil de habilidades e detalhamento do progresso, com música de foco para estudar.

![Estatísticas do aluno](imagens/estatisticas.png)

### Certificados
Cada certificado tem código de verificação, página pública, QR Code e PDF.

![Meus certificados](imagens/certificados.png)

![Página pública de verificação](imagens/certificado.png)

## Meu papel

O Hexavante foi meu TCC no Técnico em Informática para Internet da Fito, feito em grupo. Eu liderei o projeto e cuidei de:

- Gestão do time: tarefas com prazo no ClickUp e acompanhamento das entregas
- Arquitetura e back-end: API, banco de dados e cache
- Front-end web, painel de moderação e versões desktop e mobile
- Deploy, documentação e testes

## Código-fonte

O Hexavante é um software proprietário e o código-fonte é privado. Este repositório serve apenas para apresentar o projeto. O acesso para avaliação pode ser solicitado ao autor.

© Hexavante. Todos os direitos reservados.

## Autor

Nicolas Kirsch Mazzini · [github.com/nicolaskmazzini-coder](https://github.com/nicolaskmazzini-coder)
