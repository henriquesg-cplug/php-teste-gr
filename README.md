# Teste Técnico: API de Controle de Estoque e Vendas

## Objetivo

Desenvolver uma API REST robusta e escalável utilizando Laravel, para gerenciar um módulo de controle de estoque e vendas para um ERP. Este teste avalia a capacidade do candidato de tomar **decisões arquiteturais**, resolver problemas de desempenho, escalabilidade e concorrência, além de documentar e justificar suas escolhas técnicas.

## Diferencial deste Teste

Ao contrário do teste de nível Sênior, **você será responsável por definir toda a arquitetura da solução**, incluindo:
- Modelagem do banco de dados
- Estrutura de camadas (Controllers, Services, Repositories, DTOs, etc.)
- Padrões de design aplicados
- Estratégias de cache, filas e otimização
- Justificativa de todas as decisões técnicas

## Requisitos Técnicos

- Laravel 10+
- PHP 8.1+
- Banco de dados à sua escolha (justifique a escolha: MySQL, PostgreSQL, SQLite, etc.)
- Testes unitários e de integração com PHPUnit
- **Conhecimento em filas (queues), cache, otimização de queries (N+1), concorrência e tarefas agendadas (cron jobs)**
- Docker (opcional, mas recomendado)

## Requisitos de Performance

Sua aplicação será testada com **10.000 vendas** no banco. Os seguintes requisitos de performance devem ser atendidos:

- **Listagem de estoque:** < 500ms
- **Consulta de venda específica:** < 300ms
- **Relatório de vendas (sem filtros):** < 2s
- **Relatório de vendas (com filtros):** < 2s
- **Criação de venda:** Resposta imediata (processamento assíncrono)

**Importante:** Queries lentas (N+1, missing indexes) resultarão em penalização na avaliação.

## Funcionalidades e Regras de Negócio

### 1. Gerenciamento de Estoque

**Regras de Negócio:**
- Registrar entrada de produtos no estoque com suas respectivas quantidades e preços de custo
- Não permitir quantidade negativa no estoque
- Manter histórico de movimentações (entrada/saída)
- Consultar o estoque atual com valores totais e lucro projetado
- Implementar uma **tarefa agendada** para arquivar ou sinalizar registros de estoque que não foram atualizados nos últimos 90 dias

**Requisitos Técnicos:**
- A consulta de estoque (`GET /api/inventory`) deve ser **otimizada e cacheada**
- Implementar controle de concorrência para múltiplas atualizações simultâneas de estoque
- Queries devem evitar N+1
- Considerar performance com 10k vendas no banco

### 2. Processamento de Vendas

**Regras de Negócio:**
- Registrar uma venda com múltiplos itens
- Calcular automaticamente o valor total e a margem de lucro
- Validar disponibilidade de estoque antes de confirmar a venda
- Atualizar estoque após venda confirmada
- Não permitir venda de produtos sem estoque suficiente

**Requisitos Técnicos:**
- O processamento da venda e a atualização do estoque devem ser movidos para uma **fila assíncrona**
- A resposta da API deve ser imediata (não aguardar processamento)
- Implementar mecanismo de **concorrência** para garantir integridade ao processar múltiplas vendas simultâneas
- Implementar transações para garantir consistência de dados
- A consulta de uma venda (`GET /api/sales/{id}`) deve ser otimizada

### 3. Relatórios

**Regras de Negócio:**
- Gerar relatório de vendas por período
- Filtrar por produto específico (SKU)
- Exibir total de vendas, lucro e quantidade vendida

**Requisitos Técnicos:**
- Endpoint deve ser otimizado para grandes volumes de dados (10k+ vendas)
- Considerar cache para relatórios frequentes
- Queries agregadas devem ser eficientes (usar índices apropriados)
- Tempo de resposta esperado: < 2 segundos para qualquer filtro

## Requisitos Obrigatórios

### Funcionalidades
1. Implementar um **evento** que seja disparado quando uma venda for finalizada
2. Acionar um **Job** para atualizar o estoque de forma **assíncrona**
3. Aplicar **testes unitários e de integração** para as principais funcionalidades
4. Implementar mecanismo de **concorrência** (locks otimistas ou pessimistas)
5. Implementar **cache** para consultas de estoque
6. Implementar **tarefa agendada** para limpeza/arquivamento de dados antigos
7. Endpoint de relatório deve aceitar filtros via query parameters

### Decisões Arquiteturais
8. **Modelar o banco de dados** (defina tabelas, campos, índices, constraints)
9. **Definir arquitetura de camadas** (explique sua estrutura de pastas e responsabilidades)
10. **Escolher e justificar padrões de design** utilizados
11. **Documentar estratégias de otimização** implementadas

## Endpoints Obrigatórios

- `POST /api/inventory` - Registrar entrada de produtos no estoque
- `GET /api/inventory` - Obter situação atual do estoque
- `POST /api/sales` - Registrar uma nova venda
- `GET /api/sales/{id}` - Obter detalhes de uma venda específica
- `GET /api/reports/sales` - Gerar relatório de vendas com filtros

## Dados para Teste

A aplicação deve incluir **seeders** que gerem um volume significativo de dados para simular um ambiente real:

- **Produtos:** 100 produtos diferentes com preços de custo e venda variados
- **Estoque:** Movimentações iniciais de entrada para todos os produtos
- **Vendas:** 10.000 vendas históricas distribuídas nos últimos 12 meses
- **Itens de Venda:** Média de 2-5 itens por venda (20.000 a 50.000 registros)

**Objetivo:** Avaliar se sua solução funciona bem com volume realista de dados. As queries e otimizações devem considerar esse cenário.

**Dica:** Use factories e seeders eficientes. Não trave seu ambiente local com dados demais - seja estratégico na geração.

## Entrega

### 1. Repositório Git Público
- GitHub, GitLab ou Bitbucket
- Código limpo e bem organizado
- Commits com mensagens descritivas

### 2. README Completo
Seu README deve conter:

#### a) Instruções de Instalação e Execução
- Como instalar dependências
- Como configurar o ambiente
- Como rodar migrações e seeders
- Como executar testes
- Como rodar a aplicação

#### b) Decisões Arquiteturais (OBRIGATÓRIO)
Documente e justifique suas escolhas:

**Banco de Dados:**
- Qual banco escolheu e por quê?
- Como modelou as tabelas?
- Quais índices criou e por quê?
- Quais constraints aplicou?
- Diagrama ER (pode usar Mermaid ou imagem)

**Arquitetura:**
- Como organizou a estrutura de pastas?
- Quais camadas criou (Controller, Service, Repository, etc.)?
- Por que escolheu essa arquitetura?
- Quais padrões de design aplicou e onde?

#### c) Melhorias Futuras
- O que você faria se tivesse mais tempo?
- Como escalaria essa aplicação de 10k para 100k vendas?
- Quais melhorias de segurança implementaria?
- Que mudanças faria no banco para lidar com 1M de vendas?

#### d) Exemplo de Requisições
- Inclua exemplos de cURL ou Postman para testar os endpoints

### 3. Testes Automatizados
- Testes unitários para Services/Repositories
- Testes de integração para endpoints
- Testes de concorrência (se possível)

## Prazo

**72 horas** a partir do recebimento do teste.

## Envio

Enviar para o e-mail: **henrique.souza@cplug.com.br** o link do repositório público.

## Dúvidas?

Se tiver dúvidas durante o teste, pode enviar email para henrique.souza@cplug.com.br. Responderemos em até 24h.

---

**Boa sorte!** 🚀

