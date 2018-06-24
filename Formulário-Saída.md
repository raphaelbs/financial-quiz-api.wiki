Este documento descreve a entidade do Formulário de Saída.

Esta entidade contém os valores do [[Formulário Entrada]]. Representa os dados salvos no banco de dados.

| Campo                              | Tipo     | Descrição                                                           | Obrigatório | Padrão |
| ---------------------------------- | -------- | ------------------------------------------------------------------- | ----------- | ------ |
| \_id                               | ObjectId | Id único                                                            | sim         | -      |
| question | string      | Pergunta realizada | sim         | sim      |
| answer | string      | Resposta escolhida/descrita pelo usuário | sim         | -      |
| children | [[Formulário de Saída]]\[]      | Array de sub Formulários de saida | não         | -      |
