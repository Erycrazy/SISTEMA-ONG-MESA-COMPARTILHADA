# 🍽️ Mesa Compartilhada

Sistema web de gestão de estoque, doações e entregas para uma ONG de alimentos.

![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-38B2AC?logo=tailwindcss&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)
![Versão](https://img.shields.io/badge/vers%C3%A3o-5.0-blue)

> Projeto acadêmico criado para uma ONG fictícia, com foco em resolver problemas reais de quem trabalha com doação de alimentos: controle de validade, estoque mínimo e organização das entregas.

---

## 📌 Sobre o projeto

ONGs de alimentos costumam controlar doações e entregas em cadernos ou planilhas. Isso leva a perdas por vencimento, falta de itens sem aviso e nenhum histórico do que cada família recebeu.

A **Mesa Compartilhada** centraliza tudo em um só lugar: quem doa, o que entra, o que sai, quem solicita e quando a entrega está prevista, com alertas e relatórios para apoiar as decisões do dia a dia.

## ✨ Funcionalidades

### Estoque
- Cadastro e edição de produtos com categoria, unidade de medida, estoque mínimo, controle de validade e peso por unidade
- Resumo por produto, com totais na unidade de medida de cada item (kg, litro, unidade etc.)
- **Alertas** de estoque mínimo e de vencimento, com antecedência configurável por produto

### Doações e doadores
- Cadastro, edição e inativação de doadores
- Registro de doações com múltiplos itens, lote e validade

### Solicitações e entregas
- Cadastro, edição e inativação de solicitantes
- Solicitações com previsão de entrega opcional
- **Fila de entregas por prazo**, com abas, ordenação por urgência e filtro por data
- **Reagendamento** de entregas pendentes, com motivo e histórico (quem alterou e quando)
- Saldo disponível calculado pelo backend, para não solicitar mais do que existe

### Movimentações e rastreabilidade
- Histórico completo de entradas e saídas
- **Estorno por lote**, preservando a rastreabilidade em vez de apagar registros
- Ajuste manual de lote com motivo obrigatório

### Relatórios
- Visão geral, doações, solicitações e entregas, estoque crítico e histórico por solicitante
- Filtro por período e **exportação em CSV**
- Todos os cálculos são feitos no backend

### Funcionários e segurança
- Cadastro e edição de funcionários
- Login obrigatório com autenticação **JWT** e rotas protegidas
- **Validação de CPF** e bloqueio de CPF duplicado
- Proteção para não inativar o único administrador do sistema
- Registro de logs

---

## 🚀 Como executar (Windows)

A forma mais simples é baixar a versão pronta na aba **[Releases](../../releases)**. A versão mais recente é a **V5.0**.

1. Baixe o arquivo `SISTEMA ONG - V5.0.zip` na última release.
2. Extraia o conteúdo em uma pasta.
3. Abra a pasta e execute o **`EstoqueAPI.exe`**.
   - Se o Windows Defender exibir um aviso, clique em **Mais informações** e depois em **Executar assim mesmo**.
4. Abra o navegador e acesse **http://localhost:5235**.
   - Use exatamente `http`, sem o "s".

### Requisitos
- Windows
- [ASP.NET Core Runtime 10.0](https://dotnet.microsoft.com/download) instalado

### Problemas comuns
- **A janela do terminal fecha assim que abre:** normalmente o runtime do ASP.NET Core não está instalado. Instale a versão indicada acima e tente novamente.
- **A página não carrega:** confirme que o endereço começa com `http://` e que o `EstoqueAPI.exe` continua aberto.

<!-- Se quiser, adicione aqui o usuário e a senha padrão para o primeiro acesso. -->

---

## 🧱 Arquitetura

A API em ASP.NET Core organiza o código em camadas, mantendo as regras de negócio fora dos controllers:

```
Controllers  →  recebem a requisição e devolvem a resposta
Services     →  regras de negócio
DTOs         →  contratos de entrada e saída da API
Models       →  entidades do banco
```

No frontend, cada área tem um **hook** próprio (`useEstoque`, `useDoacao`, `useSolicitacao`, `useRelatorios` e outros), que concentra chamadas e estado. Todas as requisições passam por um único cliente **axios**, com *interceptor* que anexa o token JWT.

**Decisões de projeto**
- **Ponto único de alteração de estoque:** todo movimento passa pelo mesmo caminho, garantindo histórico e consistência.
- **Estorno em vez de exclusão:** erros são corrigidos sem perder o rastro.
- **Alerta de validade por produto:** arroz e verdura não vencem no mesmo prazo.
- **Cálculos no backend:** o número exibido é sempre o mesmo, independente do navegador.
- **Em produção, a API serve o frontend** compilado (`wwwroot`), então é um único processo e um único executável.

### Entidades principais
`Usuario` · `Doador` · `Produto` · `Estoque` · `Doacao` · `DoacaoItem` · `Solicitante` · `Solicitacao` · `SolicitacaoItem` · `Logs`

---

## 🛠️ Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Backend | ASP.NET Core, C#, Entity Framework Core, AutoMapper |
| Autenticação | JWT |
| Banco de dados | SQLite |
| Frontend | React, Vite, Tailwind CSS, axios |

---

## 📦 Versões

| Versão | Destaques |
| --- | --- |
| **V5.0** | Edição de funcionários, solicitantes e doadores; validação de CPF e CPF duplicado; correção na inativação do único admin; correções de bugs e validações |
| **V4.5** | Reformulação completa da tela de relatórios; mais rastreabilidade; correção do fuso horário (UTC) na aba de doações |
| **V4.0** | Modularização do frontend e do backend; relatórios integrados; reformulação das telas de Estoque e Solicitações; validade mais prática e inteligente; correções de login, solicitação, validade e lotes |
| **V3.0** | Primeira versão completa do sistema (versão antiga) |

---

## 🗺️ Roadmap

- [ ] Permissões por perfil (Admin e Funcionário)
- [ ] Rotina de backup
- [ ] Containerização com Docker (imagem única, banco SQLite em volume) e Docker Compose
- [ ] Testes automatizados
- [ ] Notificações de vencimento por e-mail ou WhatsApp
- [ ] Painel inicial (dashboard)

---

## 📸 Telas

<!-- Adicione aqui prints do sistema. Sugestão: Login, Estoque (aba de totais), Solicitações (fila de entregas), Movimentações e Relatórios.
![Estoque](docs/estoque.png)
-->

---

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👤 Autor

**Eric R. E.**
GitHub: [@Erycrazy](https://github.com/Erycrazy)
