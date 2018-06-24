Este documento descreve a entidade do Formulário de Entrada.

Esta entidade contém campos e seus tipos para apresentação dinâmica. Representa o cadastro do formulário que será apresentado na tela.

| Campo    | Tipo                          | Descrição                                               | Obrigatório | Padrão |
| -------- | ----------------------------- | ------------------------------------------------------- | ----------- | ------ |
| \_id     | ObjectId                      | Id único                                                | sim         | -      |
| type     | string                        | Tipo do formulário de entrada                           | sim         | -      |
| label    | string                        | Descrição do formulário, a pergunta a ser respondida    | não         | -      |
| required | boolean                       | Obrigatoriedade deste formulário de entrada             | sim         | false  |
| children | Array<[[Formulário Entrada]]> | Conjunto de formulários de entrada que pertencem a este | não         | -      |
