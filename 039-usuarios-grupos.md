# Gerenciamento de usuários e grupos 05
## Alterar senhas

### Comando passwd

Gerenciamento de senhas: comando passwd  
Configurar a senha de um usuário, além de algumas opções de conta.  
`passwd [opções] username` Sem opções troca a senha    
`-l` Trava a senha da conta especificada  
`-u` Destrava senha da conta especiicada  
`-d` Exclui a senha de um usuário  
`-e` Força a expiração da senha  
`-x dias` faz com que a senha funcione apenas pela quantidade de dias especificada  
`-n dias` quantidade mínima de dias que o usuário precisa aguardar para poder trocar a sua senha  
`-w dias` Define a quantidade de dias apartir do qual o usuário começa a areceber aviso de expiração de senha  
`-S` Exibe o status da conta  
