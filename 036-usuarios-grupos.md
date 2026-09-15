# Gerenciamento de usuários egrupos 02
## /etc/group e /etc/gshadow

### /etc/group
Define os grupos aos quais os usuários pertencem.
São usados para aplicar permissões de acesso a recursos do sistema.
Gerênciamento e monitoramento de usuários.

    filipe:x:1000:
      1    2   3   4

1 - nome do grupo
2 - senha
3 - GID
4 - lista de membros, separados por vírgulas

cdrom:x:24:filipe,joão

### /etc/gshadow
Possui as senhas criptografadas para cada grupo.

    sambashare:!::filipe
         1     2 3  4

1 - nome do grupo  
2 - senha criptografada; ! = usuários que não são membros do grupo não podem acessá-lo  
3 - administradores do grupo  
4 - membros do grupo  

Comando `groups` - permite descobrir de quais grupos um usuário é membro.  
`groups username` 

Comando `id` - mostra os IDs de grupos e usuários e os grupos aos quais ele pertence.  
`id [opções] username`  
`-g` GID do grupo primário do usuário (--group)  
`-G` Todos GIDs dos grupos do usuário.  
`-n` Mostra os nomes dos grupos em vez dos GIDs (combinar com g ou G)  
