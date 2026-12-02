# 🛡️ Laboratório Prático: Testes de Autenticação e Enumeração

> **Aviso:** Projeto feito em ambiente de laboratório apenas para fins de estudo em Segurança da Informação.

## 📌 O que eu fiz neste laboratório

Neste projeto, realizei simulações práticas para entender como funcionam ataques de senhas e como proteger os sistemas contra eles, alem de que entender ainda mais que a maior falha da cyberseguranca é o ser humano.

---

### 1. Ataque de Força Bruta em FTP
* **O que foi feito:** *Primeiro, enviei pacotes pro ip (`192.168.56.102`), pra testar a resposta da maquina, e apos isso utulizei do nmap, pra descobrir quais portas estavam abertas, e simulando uma lista de usarios e senhas utilizei o medusa no ip no servico ftp pra descobrir o acesso a o usuario e senha da maquina.*
* **Resultado:** *Consegui acessar o sistema e utilizar comandos basicos como cd,ls,mkdir,porem nao consegui usar o cat pra ler txt e nem o nano.*

*<img width="796" height="257" alt="image" src="https://github.com/user-attachments/assets/c294b38e-9b34-4eb1-8c0e-5e0a21210f9a" />
<img width="1263" height="774" alt="image" src="https://github.com/user-attachments/assets/ba54eb99-927a-4b26-bebe-3c2e5ae928ce" />
*

---

### 2. Automação de Tentativas em Formulário Web (DVWA)
* **O que foi feito:** *acessei um site de formulario 192.168.56.102/dvwa/login.http , e nesse formulario tinha uma requisiçao de login e senha, e usando o f12 no navegador conseguia abrir o modo de desenvolvedor pra entender oque acontecia caso errase e pra onde ia as request, assim criando uma simulacao de wordlists utilizando o medusa pra acessar o link do site em http e testar os usuarios e senhas.*
* **Resultado:** *tive problemas, pois mesmo tentando diversas vezes ele dava infinitos usuarios e senha corretos, no terminal mas nunca o certo pro acesso do site, nao sei se foi devido a minha userlist, e passwdlist ser longa, mas tive problemas com esse metodo.*

 <img width="1897" height="888" alt="image" src="https://github.com/user-attachments/assets/867aac9f-e436-4406-8b00-429e9245f219" />

---

### 3. Enumeração e Password Spraying em SMB
* **O que foi feito:** *aprendi que utilizando o enum4linux eu posso ver os usuarios que o sistema possui, e assim criar uma lista de usuarios, e uma lista de senhas comumns/faceis pra tentar acesso silencioso sem bloquear o acesso, com o medusa pra utilzar varias senhas em um unico login em um intervalo de tempo para nao bloquear e acionar a seguranca do sistema, assim conseguindo acesso ao smb via smbclient. *
* **Resultado:** *consegui acesso ao smbclient, podendo baixar arquivos ou ver as transferencias do sistema.*

<img width="1251" height="794" alt="image" src="https://github.com/user-attachments/assets/113c8c74-fccf-4bff-8cf2-10bb2f55d722" />
<img width="1170" height="240" alt="image" src="https://github.com/user-attachments/assets/7970c6b0-ef0d-4324-a995-a546ed99d910" />
<img width="1260" height="752" alt="image" src="https://github.com/user-attachments/assets/7d50f886-da25-4d2a-a21e-5ffcdeb99599" />


---

## 🔒 Como proteger (Mitigação)
* Usar senhas fortes e diferentes para cada serviço.
* Limitar o número de tentativas de login erradas (bloqueio temporário ou CAPTCHA).
* Desativar serviços antigos ou acessos sem senha (como login anônimo no FTP e SMB).
