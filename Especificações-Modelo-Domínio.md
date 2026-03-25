# Especificação de Modelo de Domínio

## Sistema de Assinatura de Cestas Semanais

---

## 1. Visão Geral

Este documento descreve o modelo de domínio de um sistema de assinatura de cestas semanais de produtos hortifrúti. O objetivo é representar os principais conceitos do negócio, suas relações e regras, de forma independente de tecnologia.

---

## 2. Entidades do Domínio

### Assinante

Representa o cliente do sistema.

* Possui dados pessoais como nome, email e celular
* Pode possuir uma ou mais assinaturas
* Deve validar seu celular via código SMS

### Assinatura

Representa o vínculo ativo entre o assinante e o serviço.

* Possui um plano associado
* Controla o ciclo de vida da assinatura
* Gera uma cesta semanal
* Possui um status

### PlanoAssinatura

Define as características de uma assinatura.

* Define quantidade de frutas, legumes e verduras
* Define preço da assinatura

### CestaDaSemana

Representa a cesta gerada para uma semana específica.

* Contém itens selecionados
* Possui status
* Possui valor total

### ItemCesta

Representa um item dentro da cesta.

* Referencia um produto
* Possui quantidade e unidade

### Produto

Representa um item disponível para seleção.

* Possui nome, tipo e unidade
* Pode ser fruta, legume ou verdura

### CatalogoSemana

Representa os produtos disponíveis em uma semana.

* Contém produtos disponíveis
* Permite busca por tipo

### EnderecoEntrega

Representa o endereço onde a cesta será entregue.

### PreferenciaEntrega

Define preferências de entrega do assinante.

* Dia da semana
* Turno
* Próxima entrega

### Pagamento

Representa o pagamento da assinatura.

* Possui status
* Está associado a um cartão de crédito

### CartaoCredito

Representa os dados de pagamento do cliente.

### CodigoSMS

Representa o código de verificação enviado ao usuário.

* Possui validade
* Pode ser validado

### Protocolo

Representa um identificador gerado para operações.

### Notificacao

Representa uma comunicação enviada ao assinante.

* Pode ser SMS, email ou push

---

## 3. Relacionamentos

* Um Assinante possui uma ou mais Assinaturas
* Uma Assinatura possui:

  * um PlanoAssinatura
  * uma CestaDaSemana
  * um EnderecoEntrega
  * um Pagamento
  * um Protocolo
* Uma CestaDaSemana possui um ou mais ItemCesta
* Um ItemCesta referencia um Produto
* Um CatalogoSemana contém vários Produtos
* Um Pagamento utiliza um CartaoCredito
* Uma Assinatura pode gerar várias Notificacoes

---

## 4. Regras de Negócio

### Assinatura

* Uma assinatura só pode ser ativada após pagamento aprovado
* Uma assinatura deve possuir um plano válido
* Cada assinatura gera exatamente uma cesta por ciclo

### Cesta

* Deve respeitar as quantidades definidas no plano
* Só pode ser aprovada após seleção completa dos itens

### Pagamento

* Pode estar nos estados: pendente, aprovado ou recusado
* Deve ser validado por um serviço externo

### Código SMS

* Possui tempo de expiração
* Deve ser validado antes da ativação do assinante

### Catálogo

* Apenas produtos disponíveis na semana podem ser selecionados

---

## 5. Estados

### StatusAssinatura

* AGUARDANDO → APROVADO → ATIVO → CANCELADO

### StatusCesta

* EM_SELECAO → AGUARD_APROVACAO → APROVADA

### StatusPagamento

* PENDENTE → APROVADO ou RECUSADO

---

## 6. Comportamentos do Domínio

* Gerar protocolo de assinatura
* Calcular valor total da cesta
* Validar dados de pagamento
* Confirmar pagamento
* Enviar notificações
* Validar código SMS

---

## 7. Observações

* O modelo representa apenas regras de negócio, sem detalhes de implementação
* Integrações externas (como operadoras de cartão) devem ser tratadas como serviços externos

---

## 8. Conclusão

Este modelo de domínio fornece uma base estruturada para o desenvolvimento do sistema, permitindo alinhamento entre regras de negócio e implementação técnica.
