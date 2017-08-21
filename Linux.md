# Comandos Básicos

* cd  
* ls
* mv
* rm
* mkdir
* rmdir
* pwd
* man
* top
* help

# servidor

**Para se conectar ao servidor:**

`ssh -p [porta] usuario@dominio`

---
**Para enviar um arquivos do computador local para o servidor:**

`scp -P [porta] arquivo.txt usuario@dominio`

**Para enviar dois ou mais arquivos do computador local para o servidor:**

`scp -P [porta] arquivo.txt arquivo_2.txt usuario@dominio`

**Para enviar uma pasta do computador local para o servidor:**

`scp -P [porta] -r /pasta usuario@dominio:./`

---

**Para copiar um arquivo do servidor para o computador local:**

`scp -P [porta] usuario@dominio:./pasta/arquivo.txt /home/userlocal/pasta/`

**Para copiar dois ou mais arquivo do servidor para o computador local:**

`scp -P [porta] usuario@dominio:./pasta/\{arquivo.txt, arquivo_2.txt\} /home/userlocal/pasta/`

**Para copiar uma pasta do servidor para o computador local:**

`scp -P [porta] -r usuario@dominio:./pasta /home/userlocal/pasta/`

**Para mandar arquivo do servidor para o computador local:**

---


# Processos

Para ver um processo utilize o comando `top` ou `htop`

Para colocar o processo em segundo plano (_background_) `bg %[numero/nome do processo]`

Para colocar o processo em primeiro plano (_foreground_) `fg %[numero/nome do processo]`

Para matar o processo ativo atual `Ctrl + c`

Pausar ou parar o processo ativo atual `Ctrl + z`

Para listar os comandos interrompidos ou em execução `jobs` 

