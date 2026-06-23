# Resolução de Sistemas Lineares — Método do Escalonamento

![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-page-E34F26?logo=html5&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-success)
![Status](https://img.shields.io/badge/status-funcional-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

## Visão Geral

Ferramenta web de página única que resolve **sistemas lineares de até 10×10** usando o **método do escalonamento (eliminação de Gauss)**. O projeto resolve o problema de calcular e, principalmente, **visualizar passo a passo** a transformação de uma matriz aumentada até a solução final — útil para fins didáticos em álgebra linear e métodos numéricos. Toda a lógica roda no navegador, sem back-end e sem dependências externas.

## Arquitetura e Fluxo Lógico

Todo o aplicativo está contido em um único arquivo `index.html` (HTML + CSS + JavaScript), mas é organizado em responsabilidades lógicas bem definidas:

- **Camada de Entrada:** `buildTable()` gera dinamicamente a tabela de inputs conforme a dimensão escolhida, e `readMatrix()` lê os coeficientes informados pelo usuário.
- **Camada de Processamento (Núcleo):** `gaussianElimination()` executa o escalonamento da matriz aumentada; `addStep()` registra cada operação intermediária para exibição.
- **Camada de Apresentação:** `matrixTable()` e `showOriginal()` renderizam a matriz original, enquanto `renderSolution()` exibe o resultado final das incógnitas.

Fluxo: o usuário define a dimensão → gera a tabela → preenche os coeficientes → aciona **Resolver** → o algoritmo escalona a matriz registrando cada passo → a solução e o histórico de operações são renderizados na tela.

## Tecnologias Utilizadas

- **HTML5** — estrutura da interface
- **CSS3** — estilização (embutida no documento)
- **JavaScript (Vanilla)** — lógica de escalonamento e manipulação do DOM
- **Sem frameworks e sem dependências externas**

## Pré-requisitos

- Um navegador web moderno (Chrome, Firefox, Edge, etc.).
- Nenhuma instalação, build ou servidor é necessário.

## Instalação e Configuração

Clone o repositório:

```bash
git clone https://github.com/juanmmendes/Escalonamento.git
cd Escalonamento
```

Não há dependências a instalar nem variáveis de ambiente a configurar.

## Como Usar

Abra o arquivo diretamente no navegador:

```bash
# Linux
xdg-open index.html

# macOS
open index.html

# Windows
start index.html
```

Na interface:

1. Clique em **Gerar Tabela** para criar os campos da matriz (ou use **Exemplo 3×3** para um caso pré-preenchido).
2. Informe os coeficientes do sistema linear.
3. Clique em **Resolver (Escalonamento)** para obter a solução e ver cada passo da eliminação.
4. Use **Limpar** para reiniciar.

## Estrutura do Projeto

```
Escalonamento/
└── index.html   # Aplicação completa: interface, estilos e lógica de escalonamento (Gauss)
```

## Contribuição e Licença

Contribuições são bem-vindas. Faça um fork, crie uma branch (`git checkout -b feature/minha-melhoria`), faça commit e abra um Pull Request descrevendo a melhoria proposta.

Distribuído sob a licença **MIT**.
