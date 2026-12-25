# Miau Hair — Catálogo Público de Produtos

Catálogo público somente-leitura (apenas metadados em JSON, sem fotos e sem dados pessoais) consumido pelo app **Miau Hair** (`com.filipe.miauhair`) para enriquecer a leitura de rótulos offline.

## Arquivos
- `version.json`: controle de versão (`schemaVersion`, `catalogVersion`, `updatedAt`, `productCount`).
- `produtos_catalogo.json`: lista de produtos, ativos/notas e palavras-chave de correspondência para OCR.

## Como adicionar novos produtos
1. Adicione a entrada em `produtos_catalogo.json` (respeitando `nome` ≤ 60 chars, `marca` ≤ 40 chars e `tagsComposicao` dentro das opções padrão do app).
2. Incremente `catalogVersion` tanto em `produtos_catalogo.json` quanto em `version.json` e atualize `updatedAt` e `productCount`.
3. Faça commit/push na branch `main`. Os apps instalados atualizam automaticamente em segundo plano (com fallback embutido caso estejam offline).
