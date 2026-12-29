# Gerenciamento de usuários egrupos 04
## Criar usuários

### Comandos useradd e adduser

Comando useradd - Criar uma conta de usuário no sistema.  

`useradd [opções] conta`  
`-c comentário` # Define o campo comentário (nome de usuário, telefone, etc)  
`-d dir_home`  # definir o diretório home do usuário  
`-m`  #cria e preenche o diretório home  
`-s shell` # Usa o shell como padrão da conta  
`-e data_expiração`  # Data na qual a conta será desabilitada - formato AAAA-MM-DD  
`-u UID`  # UID desejada para o usuário  

`sudo useradd -m -c "Carlos Chagas" -s /bin/bash chagas`  

`cat /etc/passwd`  

Comando adduser - Script em Perl que utiliza o programa useradd para realizar tarefas de criação de usuários no Debian e derivados; no Red Hat e derivados é apenas um link simbólico para o useradd.  
Pode ser utilizado para adicionar um usuário a um grupo:  
`adduser usuário_existente grupo_existente`  

Para criar um usuário:  
`adduser conta_usuário`  

O script está presente no diretório /usr/sbin  
`cd /usr/sbin`  
`ls | less`  
`nano adduser`   
