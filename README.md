# StockOS 📦

**Controle simples no balcão, estoque sempre em dia.**

O StockOS é uma interface web de gestão e inteligência de estoque feita para ajudar pequenos e médios comércios a controlar produtos, registrar vendas rápidas e planejar reposições com clareza.

## O problema

Sem visão clara do saldo, do giro e do prazo dos fornecedores, o comerciante descobre que um item acabou só quando o cliente pede — ou imobiliza dinheiro comprando o que não gira.

- Acompanha **50 produtos** na base de demonstração, com **180 dias** de histórico por item e **7 dias** de projeção diária de saldo.
- Reúne no mesmo lugar o balcão (**Saída rápida**), o controle diário (**Estoque**, **Fornecedores** e **Pedidos**) e a análise (**Curva ABC**, **Previsão** e **Reposição**).

## Como funciona

| 1. Estoque | 2. Saída rápida | 3. Pedidos e fornecedores | 4. Inteligência | 5. Reposição |
|:---:|:---:|:---:|:---:|:---:|
| Busca, categorias personalizadas, filtro múltiplo, curva ABC, cadastro, edição e barras de saldo | Busca por nome ou ID, carrinho, descontos em R$ ou %, pagamento, parcelas e comprovante 58/80 mm | Cadastro de fornecedores com telefone e e-mail, vínculo por ID e pedidos com rascunho, confirmação e recebimento | Previsão de 7 dias com gráfico consolidado ou por produto e ranking da Curva ABC por faturamento | Simulação de prazo e estoque de reserva, seleção de itens e custo estimado de compra |

A interface foi construída em HTML, CSS e JavaScript puros (sem frameworks nem dependências externas), com tema claro e escuro, exportação CSV, menu móvel e navegação por teclado.

## Como abrir e testar

Requer **Node.js 20 ou superior** (não é necessário rodar `npm install`):

```powershell
npm start
```

Abra `http://localhost:3000` no navegador. Para desenvolvimento com reinício automático, use `npm run dev` (abrir `index.html` via `file://` não é suportado por causa dos módulos ES).

Para rodar a suíte automatizada (**24 testes** cobrindo categorias, descontos, saída rápida, curva ABC, reposição, fornecedores e integridade da demonstração):

```powershell
npm test
```

## Situação do projeto

O StockOS abre em **modo de demonstração** claramente identificado. O catálogo inicial vem da base de referência, enquanto histórico, projeções e vendas de teste são locais e salvos apenas no navegador — sem exigir PHP, MySQL ou execução do modelo Python nesta etapa, e sem exibir métricas fictícias de precisão.

Em **Pedidos**, a opção **Restaurar demonstração** limpa os testes e volta ao catálogo inicial. O back-end, a API de produção e o banco de dados são privados e não fazem parte deste repositório.

## Equipe

- Lucas Lima (`LucasLn7`): desenvolvimento, API PHP e banco de dados
- Thiago Almeida (`ThiagoAlmeida011`): interface v2, saída rápida, testes e documentação

## Direitos

© 2026 StockOS (Lucas Lima e Thiago Almeida). Todos os direitos reservados.

Este repositório contém apenas a versão de demonstração e teste do sistema. O código de produção, a API e o banco de dados são privados. Nenhuma licença de uso ou cópia é concedida sem autorização prévia da equipe.
