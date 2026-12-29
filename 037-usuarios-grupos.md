# Gerenciamento de usuários egrupos 03
## Arquivos de senha shadow

### /etc/shadow
Contém as senhas criptografadas dos usuários e outras informações sobre as contas.

Possui 9 campos de informações.

    syslog:!:20461: : : : : :
        1  2   3   4 5 6 7 8 9

1 - Nome da conta  
2 - senha (! = não possui senha; * = conta desativada; ![senha] = conta travada; !! = senha nunca configurada)  
3 - última modificação - dias passados desde 01/01/1970 desde que a senha foi modificada pela última vez.  
4 - mínimo - dias antes que o usuário possa modificar sua senha.  
5 - máximo - dias que o usuário pode manter a mesma senha.  
6 - aviso - dias antes da expiração da senha quando o usuário começa a receber avisos.  
7 - inativo - dias após a validade da senha em a conta é desabilitada automaticamente.  
8 - expiração - quando a conta será desativada  
9 - Reservado.  

filipe:$y$j9T$prsygNmd48wkS.3Z0bjhD.$yyzHzsWvvqq0ygMJES3WHyJ455sR6F.wbyRV9i6TuYD:20778:0:99999:7:::

date -d "1970/01/01 + 20778 days"