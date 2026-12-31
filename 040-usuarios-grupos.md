# Gerenciamento de usuários e grupos 06
## Administrar grupos

### Comando gpasswd

Usado para administrar grupos no Linux  
Grava informações nos arquivos /etc/group e /etc/gshadow  

Sintaxe:  
`gpasswd [opções] grupo`  
`gpasswd grupo` -> Cria ou altera a senha do grupo  
`gpasswd -a usuario grupo` -> Adiciona o usuário ao grupo  
`gpasswd -d usuário grupo` -> Remove o usuário do grupo especificado  
`gpasswd -A usuário grupo` -> Torna o usuário administrador do grupo  

