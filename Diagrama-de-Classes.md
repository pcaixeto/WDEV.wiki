## **Dicionário**


### Usuário
| Atributos | Descrição |
| ------------- | ------------- |
| Nome  | Nome do usuário |
| Email | Email do usuário |
| Telefone | Telefone do usuário |
| Localização | Cidade e estado do usuário |
| Animais | Animais que um usuário pode ter resgatado |

| Métodos | Descrição |
| ------------- | ------------- |
| registrarAnimal() | Registrar um animal resgatado |
| solicitarAdocao() | Dar início ao processo de adoção |

O uauário pode fazer o papel tanto de adotante como resgatador. Caso ele tenha resgatado animais e os disponibilizado para adoção, estes serão exibidos em seu perfil, além das páginas de busca. Caso contrário, a lista estará vazia. 


### Animal
| Atributos | Descrição |
| ------------- | ------------- |
| Espécie  | Espécie do animal |
| Raça | Raça do animal (ou SRD) |
| Sexo | Sexo do animal |
| Faixa estária | Faixa estária (filhote, adulto, senior) |
| Apelido | Apelido para exibição do animal |

Ao registrar um animal, o usuário precisa preencher suas informações básicas como descrito no dicionário. Os animais são exibidos no perfil do usuário que o registrou, e nas págians de busca da plataforma.


### Adoção
| Atributos | Descrição |
| ------------- | ------------- |
| Id  | Identificação uníca de um processo de adoção |
| Formulário | Formulário que deve ser preenchido pelo adotante |
| Status | Status do processo de adoção |

Cada processo de adoção tem uma identificação única, o formulário que deve ser preenchido pelo usuário que deseja adotar (o adotante), e que será aprovado ou não pelo usuário resgatador. O status do processo pode ser "Finalizado", "Em avaliação" ou "Negado".
