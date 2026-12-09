# Bolso – Fintech de controle de orçamento mensal

Projeto acadêmico da FIAP (1TDS). O **Bolso** ajuda a pessoa a acompanhar quanto entra e quanto sai do bolso a cada mês, para deixar de gastar mais do que ganha.

Este repositório traz a tela **Saldo do mês**, desenvolvida com HTML e Tailwind CSS a partir das telas desenhadas no Figma.

## O que a tela mostra

- Saldo do mês em destaque, com alerta quando ele fica negativo
- Total de entradas e total de saídas do mês
- Gráfico de entradas x saídas acumuladas ao longo do mês
- Saídas por categoria
- Últimos lançamentos

## Tecnologias

- HTML5
- Tailwind CSS v4
- Sem JavaScript

## Estrutura

```
fintech-fiap/
├── index.html          # Tela Saldo do mês
├── css/
│   ├── input.css       # Arquivo-fonte do Tailwind (tema e cores do Bolso)
│   └── style.css       # CSS final gerado pelo Tailwind, usado pela página
└── assets/
    └── img/
        └── logo-bolso.svg
```

## Como abrir

Basta abrir o arquivo `index.html` no navegador. O CSS já está compilado em `css/style.css`, então a página funciona sem internet e sem instalar nada.

## Como gerar o CSS novamente (opcional)

Só é necessário se o `index.html` ou o `input.css` forem alterados:

```bash
npx @tailwindcss/cli -i ./css/input.css -o ./css/style.css
```

## Responsividade

A tela se adapta a celulares, tablets e desktop usando os breakpoints do Tailwind (`sm`, `md`, `lg`, `xl`). No celular, o menu lateral vira uma barra de navegação no topo, os cards ficam em uma coluna com o saldo em primeiro lugar e a tabela esconde as colunas secundárias.
