# NÍTIDO — Sistema de Gestão Comercial

Desenvolvido pela **Felipe Lima Digital**.

Plataforma de gestão comercial desenvolvida para centralizar e automatizar a operação de pequenos e médios estabelecimentos. A solução integra controle de estoque, gestão de vendas, cadastro de clientes, controle de crédito, indicadores de lucratividade e relatórios financeiros em uma interface moderna e responsiva.

## Problema comercial

Quando o caixa, o estoque e o fiado são mantidos em registros separados, cada venda exige conciliar quantidades, valores recebidos, custos e dívidas. O NÍTIDO reúne esses fluxos e preserva o histórico de entradas, saídas, recebimentos e estornos. O projeto surgiu de uma demanda comercial real para reduzir registros manuais e dar à equipe acesso aos mesmos dados pelo computador e pelo celular.

## Arquitetura e decisões técnicas

- **Interface e API:** Next.js, React, TypeScript e Tailwind CSS. O App Router serve a interface responsiva e a API Node.js. A PWA pode manter a interface disponível para navegação, com os dados operacionais consultados no servidor.
- **Dados e autenticação:** PostgreSQL em esquema privado com Row Level Security e Supabase Auth na configuração gerenciada. A aplicação controla as permissões dos perfis de administração e atendimento. Os testes locais também usam PGlite e PostgreSQL nativo.
- **Integridade de vendas e estoque:** a venda, a baixa e os lançamentos financeiros são gravados em uma transação. O reenvio após perda de resposta reaproveita a mesma chave de idempotência. O tratamento de cancelamentos preserva os registros de origem.
- **Relatórios:** custo médio e lucro bruto estimado, separação entre faturamento e recebimento, filtros por período e exportação CSV. A interface pagina os detalhes para reduzir o volume transferido ao caixa.

## Validação

Em dezembro de 2026, a homologação local concluiu **37 testes aprovados**. A suíte de domínio cobriu concorrência em PostgreSQL, reenvio, recuperação de backup local e permissões. A suíte em Chromium cobriu venda, recebimento, perda de conexão e consulta em outra sessão de navegador, além de fluxos responsivos em larguras de 360 a 768 px. A rodada do build comercial verificou login, logout e comportamento com HTTPS local.

Em um ensaio local com **100 mil vendas sintéticas**, o relatório integral teve mediana de **9,50 s** em três execuções. O JSON integral teve **45,84 MB**, e o da primeira página teve **66,4 kB**. Esses valores representam a execução local e orientam a homologação em nuvem.

## Capturas com dados fictícios

**Ponto de venda no computador**

![Ponto de venda do NÍTIDO com lista de produtos fictícios e carrinho de R$ 64,00](./nitido/ponto-de-venda-desktop.png)

**Controle de crédito em tela móvel**

![Caderneta do NÍTIDO mostrando R$ 25,00 em aberto após um recebimento fictício](./nitido/caderneta-celular.png)

**Felipe Lima Machado · Felipe Lima Digital**

[Voltar ao perfil](../README.md)
