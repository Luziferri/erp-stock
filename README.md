# ERP Stock

ERP simples (Flask + SQLite) para monitorizar o stock de fornecedores a partir dos ficheiros Excel que enviam: deteta reposições, ruturas, produtos novos e desaparecidos entre importações.

Em produção corre num contentor Docker num servidor TrueNAS, gerido com Dockge e acessível de forma privada via Tailscale.

## Como usar

### 1. Instalar
```bash
pip install -r requirements.txt
# ou
pip install --break-system-packages -r requirements.txt  # macOS Homebrew
```

### 2. Correr
```bash
python app.py
# ou
./run.sh
```
Abre em **http://localhost:5000**

## Funcionalidades

| Aba | Descrição |
|-----|-----------|
| **Stock — FornecedorA** | Todos os produtos do último import. Pesquisa, filtros por stock/marca, botão Monitorizar. |
| **Verificação** | Compara últimas 2 importações: Reposições (0→>0), Ruturas (>0→0), Novos, Abaixo do Limite (monitorizados), Desaparecidos. |
| **Monitorizados** | Lista de produtos acompanhados. Editar limite individual, remover. |
| **Importar** | Arrastar Excel (.xlsx/.xls/.csv). Guarda histórico e atualiza Verificação automaticamente. |
| **Definições** | Limite padrão, limpar dados, estatísticas. |
| **Ajuda** | Guia de uso. |

## Formato do Excel

O parser deteta automaticamente colunas com nomes flexíveis (PT/EN):

- **Referência**: `Referência`, `Ref`, `Código`, `SKU`, `Artigo`
- **Descrição**: `Descrição`, `Designação`, `Nome`, `Produto`
- **Stock**: `Stock`, `Qtd`, `Quantidade`, `Disponível`
- **Preço**: `Preço`, `P.V.P.`, `Preço Venda`, `Valor`
- **Marca**: `Marca`, `Fornecedor`, `Brand`
- **Categoria**: `Categoria`, `Família`, `Grupo`
- **EAN**: `EAN`, `Barcode`, `Código Barras`

Colunas extra são guardadas e mostradas.

> **Importante**: O ficheiro importado deve conter a lista **completa** do fornecedor. Produtos que não apareçam são marcados como "Desaparecidos" e removidos do Stock atual (mantidos no histórico).

## Estrutura
```
├── app.py              # Flask app
├── database.py         # SQLite (data/erp.db)
├── excel_parser.py     # Deteção inteligente de colunas
├── templates/index.html
├── Dockerfile
└── requirements.txt
```

## Deploy com Docker

```bash
docker build -t erp-stock .
docker run -d -p 8080:8080 -v erp-data:/app/data --name erp-stock erp-stock
```

A base de dados fica no volume `/app/data`, por isso sobrevive a atualizações do contentor.

## Base de dados

SQLite com tabelas: `products`, `imports`, `import_products` (snapshot por import), `monitored`, `settings`.

Limite padrão: 0 (alerta se ficar sem stock). Alterável por produto nos Monitorizados ou nas Definições.

> Os dados reais dos fornecedores não estão incluídos neste repositório.
