# 📚 Dicionário de Dados

## Estrutura dos Dados

| Campo | Tipo de Dado | Formato/Exemplo | Descrição | Valores Possíveis |
|-------|-------------|----------------|-----------|------------------|
| **ordem_compra** | Texto (String) | OC10037670, OC1002139 | Código único da ordem de compra | Código alfanumérico |
| **solicitante** | Texto (String) | Cozinha, TI, Inspeção | Departamento que solicitou a compra | Cozinha, TI, Inspeção, Manutenção, Finanças, Jurídico |
| **dt_aprovacao_comp** | Data | 31/03/2020, 02/12/2020 | Data de aprovação da ordem de compra | DD/MM/AAAA |
| **comprador** | Texto (String) | Ana Júlia, Alice Maya | Nome do comprador responsável | Ana Júlia, Alice Maya, Carlos Eduardo, Isabella Lima |
| **nome_item** | Texto (String) | Guardanapo, Impressora multifuncional HP | Descrição do item comprado | Texto livre |
| **fornecedor** | Texto (String) | Lolipop Sup., InfoGat | Nome da empresa fornecedora | Lolipop Sup., InfoGat, AG Distrib., Electra, Zeta Consult |
| **Quantidade** | Numérico (Inteiro) | 400, 10, 1 | Quantidade de itens comprados | Valores numéricos positivos |
| **preco_unitario** | Numérico (Decimal) | 5,37, 399,1 | Preço unitário do item em reais | Valores numéricos positivos |
| **valor_total** | Numérico (Decimal) | 2.148, 399 | Valor total da compra (quantidade × preço unitário) | Valores numéricos positivos |
| **dt_prazo_entrega** | Data | 13/04/2020, 14/12/2020 | Data prevista para entrega | DD/MM/AAAA |
| **dt_real_entrega** | Data | 14/04/2020, 23/12/2020 | Data efetiva da entrega | DD/MM/AAAA ou vazio |
| **status_compra** | Texto (String) | Compra concluída, Compra cancelada | Status atual da ordem de compra | Compra concluída, Compra cancelada |
| **resp_cancelamento** | Texto (String) | Fornecedor, Comprador | Responsável pelo cancelamento quando aplicável | Fornecedor, Comprador ou vazio |
| **ano** | Numérico (Inteiro) | 2020 | Ano extraído da data de aprovação | AAAA |
| **status_pedido** | Texto (String) | Atrasado, Dentro Prazo | Status de pontualidade da entrega | Atrasado, Dentro Prazo |
| **dias_atrasado** | Numérico (Inteiro) | -1, -9, 6 | Diferença em dias entre entrega real e prazo | Valores negativos = atraso, positivos = antecipação |
