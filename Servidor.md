# Servidor

**Para se conectar ao servidor:**

`ssh -p [porta] [user]@[ip]`

`[senha]`

**Para enviar arquivos do computador local para o servidor:**

`scp -P [porta] [endereço_do_arquivo.txt] [user]@[ip]`

`[senha]`

**Para enviar pasta do computador local para o servidor:**

`scp -P [porta] -r [/endereço_da_pasta] [user]@[ip]`

`[senha]`

**Para copiar um arquivo do servidor para o computador local:**

`scp -P [porta] [user]@[ip]:[endereço_do_arquivo.txt] [destino_local]`

`[senha]`

**Para copiar uma pasta do servidor para o computador local:**

`scp -P [porta [user]@[ip]:[/endereço_da_pasta] [destino_local]`

`[senha]`