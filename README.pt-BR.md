# ✈ Clube de Viagens

[English](README.md) · **Português**

Sistema web para uma **agência de viagens por assinatura**: CRM de vendas, diagnóstico de milhas, planos com limite anual de emissão, gestão de milhas e um painel próprio para cada cliente.

> **Projeto de portfólio.** O nome, os planos, os preços e todos os clientes são **fictícios**. Os valores servem só para demonstrar as regras de negócio.

![Painel de planos e produtos](docs/planos-produtos.png)

## O problema

Quem gasta bastante no cartão e quer viajar mais costuma usar mal os pontos e as milhas. A agência resolve isso com uma assinatura mensal: o cliente emite passagens e hospedagens a preço de custo, até um limite anual, e no plano mais alto recebe gestão completa de milhas.

Para operar esse modelo, a equipe precisa saber, para cada cliente:
- quanto do limite ele já usou e quanto economizou;
- quais produtos do plano ele usa;
- em que etapa da venda está cada lead.

O cliente, por sua vez, quer ver tudo isso sem pedir relatório.

## O que o sistema faz

**Para a equipe**
- **CRM em kanban:** lead, conversa, diagnóstico, reunião, proposta, fechamento com onboarding em 48h e cliente ativo. Tem meta, funil, agenda de próximos passos e histórico de cada lead.
- **Diagnóstico do cliente:**
  - gasto no cartão (mínimo e máximo), viagens que já faz e que gostaria de fazer, programas e saldo;
  - posição do cartão atual em rankings públicos;
  - pontos por ano em cenário mínimo e máximo, economia estimada e plano indicado.
- **Planos e produtos:** três planos com três níveis cada. O sistema acompanha:
  - receita recorrente (MRR);
  - uso do limite de emissão por cliente;
  - ponto de empate da assinatura;
  - adoção de cada produto (aéreo, hospedagem, seguro, chip, carro, consultoria, gestão de milhas, comunidade).
- **Gestão de milhas:** saldos por programa, movimentações, alertas de expiração e controle de clubes de milhas (assinatura, cartão usado, data de cancelamento).
- **Importação de vendas por planilha (CSV):**
  - reconhece as colunas sozinha e acha o cliente por CPF, e-mail ou nome;
  - não duplica vendas já importadas;
  - lança cada venda no uso do limite.
- **Backup** em JSON para exportar e importar os dados.

**Para o cliente** (login só com e-mail, sem senha)
- Painel somente leitura com:
  - uso do limite e economia no formato "sem o clube x com o clube";
  - benefícios do plano;
  - saldos de milhas e próximas expirações.
- **Finanças das Viagens** (planos mais altos): controle de gastos por viagem, com teto, categorias e origem dos pagamentos. As emissões feitas pela agência já entram sozinhas.
- Funciona como **app no celular** (PWA, "Adicionar à tela inicial").

| CRM | Diagnóstico |
|---|---|
| ![CRM](docs/crm.png) | ![Diagnóstico](docs/diagnostico.png) |
| **Painel do cliente** | **Finanças das Viagens** |
| ![Painel do cliente](docs/painel-cliente.png) | ![Finanças das Viagens](docs/financas-viagens.png) |

## Como funciona por dentro

- **Um único `index.html`**, em JavaScript puro, sem framework e sem etapa de build.
- **Dois modos:**
  - **Demonstração:** com `firebase-config.js` vazio, os dados ficam no `localStorage` do navegador, já com dados de exemplo.
  - **Online:** com a configuração preenchida, usa **Firebase** no plano gratuito:
    - **Hosting** para o site;
    - **Authentication** com link mágico por e-mail ou Google;
    - **Firestore** como banco.
- **Segurança no servidor** (`firestore.rules`):
  - quem está na coleção `equipe` acessa tudo;
  - o cliente só lê o próprio cadastro e só altera os campos do app de finanças;
  - anotações internas, leads e diagnósticos ficam em coleções que o cliente não consegue ler.
- **Gravação incremental:** o app compara cada documento com a última versão salva e grava só o que mudou, em lotes.

## Rodar

**Demonstração:** abra o `index.html` no navegador, ou publique o repositório no GitHub Pages. Acessos de teste:

| Perfil | Login | Senha |
|---|---|---|
| Admin | `admin@demo.com` | `admin123` |
| Cliente | `Ana4321` | `ana123` |

**Online com Firebase:**
1. Crie um projeto no [console do Firebase](https://console.firebase.google.com).
   - Em **Authentication**, ative **Google** e **E-mail/senha** com link do e-mail.
   - Crie o **Firestore**.
2. No Firestore, crie a coleção `equipe` com um documento cujo ID é o seu e-mail em minúsculas.
3. Copie `firebase-config.example.js` para `firebase-config.js` e preencha com a configuração do seu app Web.
4. Publique:
   ```
   npx firebase-tools login
   npx firebase-tools deploy --project SEU-PROJETO
   ```
5. Clientes não precisam de cadastro no Firebase. Basta o e-mail estar na ficha do cliente.

## Estrutura

```
index.html                  app completo (HTML, CSS e JS)
firebase-config.js          null = modo demonstração
firebase-config.example.js  modelo da configuração do Firebase
firestore.rules             regras de acesso (equipe x cliente)
firebase.json               configuração de hosting e regras
manifest.webmanifest, sw.js, icon-*.png   PWA
docs/                       capturas de tela
```

## Observações

- O ranking de cartões usa dados públicos de sites especializados em milhas. Ele pode estar desatualizado e serve só de referência.
- Não é aconselhamento financeiro.
