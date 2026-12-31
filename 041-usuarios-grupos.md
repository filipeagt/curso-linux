# Gerenciamento de usuários e grupos 07
## Alterar usuários

### Comando usermod

Modifica uma conta de usuário existente  

Sintaxe:  
`usermod [opções] usuário`  
`-u UID` -> Alterar o UID para o valor especificado  
`-s shell` -> Define um novo shell para o usuário  
`-g grupo` -> Define um novo grupo primário para o usuário  
`-G grupo1,grupo2,grupo3` -> Torna o usuário membro dos grupos especificados  
`-c comentário` -> Define oumuda o valor do campocomentários (Ex. o nome)  
`-l login` -> Muda o nome da conta do usuário para o login especificado  

