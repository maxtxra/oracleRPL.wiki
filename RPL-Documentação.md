•**Bem vindo a documentação RPL <br>**
Como funciona o RPL? <br>
Geralmente, o RPL é adicionado ao HTML para extrair dados de várias fontes de dados dentro da Responsys antes do envio do e-mail. <br> <br>

Ele também pode ser usado para fazer uma série de coisas como:<br>

declarações if-else <br>
links de referência em uma tabela de links <br>
Transferir dados para uma tabela de links <br>
atribuir variáveis <br>
analisar dados XML ou JSON <br>
cálculos matemáticos <br>
verificar valores e condições <br>
etc <br>

# Manual Responsys RPL
[Conceitos RPL](https://docs.oracle.com/en/cloud/saas/marketing/responsys-develop/RPL/RPLConcepts.htm)


***


### [View E-mail in Browser](https://docs.oracle.com/en/cloud/saas/marketing/responsys-user/tips-cmpnm.htm)

Para visualizar o e-mail no navegador utilize esse trecho de código ${form(campaign.name)}' dentro do seu html <br>

Exemplo: <br>

**`<a href='${form(campaign.name)}' target="_blank">`**

### Botão descadastrar
**`<a href="${unsubscribeLink}">Descadastre-se aqui</a>`**


## Dinamizações de E-mail
### Criando itens com variáveis dinâmicas
Ao criar um novo e-mail html, vamos em
Data sources > adicionar variáveis > inserir os nomes de variáveis e seus valores
Exemplo de código:

### Criar Assunto com Variáveis
Situação: Nome do usuário em uma tabela aparecer no assunto: <br>
${NOMEDATABELA.FIRST_NAME?skip?cap_first} olá, esse é um teste! <br>
O que usuário vê: Fulano olá, esse é um teste. <br>
nomedatabela.FIRST_NAME? = Pega o dado do campo first_name da tabela <br>
skip?= Caso não tenha primeiro nome ignora a regra <br>
cap_first= Coloca a primeira letra em maiúsculo se passar do skip <br>





