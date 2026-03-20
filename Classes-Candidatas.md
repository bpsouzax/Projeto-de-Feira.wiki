## Classes Candidatas Identificadas:

## Entidades de negócio centrais

1. Assinante — ator principal; armazena dados pessoais e de contato
2. Assinatura — objeto-raiz do caso de uso; agrega plano, cesta, endereço, pagamento e protocolo
3. PlanoAssinatura — representa as opções de plano com cotas de produtos por categoria

## Entidades da cesta

4. CestaDaSemana — agrupa os itens escolhidos pelo assinante para a semana
5. ItemCesta — representa cada produto adicionado à cesta com quantidade
6. Produto — item comercializado na feira, classificado por tipo
7. CatalogoSemana — relação de produtos disponíveis para seleção na semana corrente

## Entidades de entrega

8. EnderecoEntrega — dados do local de entrega informados pelo assinante
9. PreferenciaEntrega — dia da semana e turno preferidos para receber a cesta

## Entidades de pagamento

10. Pagamento — registra o valor, status e data da transação financeira
11. CartaoCredito — dados do cartão informados para cobrança

## Entidades de suporte ao fluxo

12. CodigoSMS — código temporário enviado para autenticação do celular
13. Protocolo — número de protocolo gerado após aprovação da assinatura
14. Notificacao — mensagens enviadas ao assinante por SMS ou e-mail

## Enumeradores

- TipoProduto — FRUTA, LEGUME, VERDURA
- StatusAssinatura — AGUARDANDO, APROVADO, CANCELADO, ATIVO
- StatusCesta — EM_SELECAO, AGUARD_APROVACAO, APROVADA
- StatusPagamento — PENDENTE, APROVADO, RECUSADO

## Ator externo

- OperadoraCartao — sistema externo acionado para validar a transação do cartão de crédito