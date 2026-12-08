# GIROVI | Logística de última milha

> Aplicativo Android autoral · piloto · estudo de caso técnico

## O desafio
Motoristas de entrega recebem listas de pacotes com endereços de qualidade variável. Alternar entre planilhas, mapas e controles de entrega gera trabalho repetitivo e dificulta retomar a operação após interrupções.

## A solução
O GIROVI reúne importação de CSV, organização de paradas, revisão de endereços e navegação externa em um fluxo de trabalho orientado ao motorista.

| Etapa | Funcionalidade |
| --- | --- |
| Importar | Ler CSV e identificar informações que exigem revisão |
| Organizar | Agrupar paradas e ordenar destinos |
| Navegar | Abrir o destino selecionado no Google Maps |
| Registrar | Confirmar entrega, adiar ou corrigir o endereço |
| Retomar | Preservar progresso e próxima parada |

## Decisões de engenharia
- Separar a navegação provisória da confirmação definitiva de um endereço.
- Manter o estado da jornada localmente em SQLite.
- Validar limites de importação e tratar inconsistências de dados.
- Assinar as versões piloto e verificar a continuidade de dados nas atualizações.

## Validação registrada durante o desenvolvimento
Em um cenário controlado com Android 8, quatro pacotes em duas paradas foram importados sem revisão manual. A sequência estimada passou de 424 para 390 segundos (aproximadamente 8% de redução **naquele cenário**, não uma garantia de economia em campo). Também foram realizados testes de retomada após interrupção e de atualização preservando o estado da jornada.

## Minha participação
Definição do problema e dos requisitos, direção de interface, testes manuais, avaliação de resultados e refinamento iterativo com ferramentas de IA como apoio ao desenvolvimento.

## Status
Piloto Android. Não é disponibilizado aqui um APK público nem o código comercial. Os dados de endereços, bancos operacionais e materiais de assinatura permanecem privados.

[Voltar ao perfil](../README.md) · [Portfólio](https://felipe-lima-digital.vercel.app/portfolio)
