[3 Kali Linux  Conexão ao serviço FTP.txt](https://github.com/user-attachments/files/35562078/3.Kali.Linux.Conexao.ao.servico.FTP.txt)[2 Kali Linux  Identificação de serviços com Nmap.txt](https://github.com/user-attachments/files/35562076/2.Kali.Linux.Identificacao.de.servicos.com.Nmap.txt)[1 Kali Linux  Teste de conectividade.txt](https://github.com/user-attachments/files/35562066/1.Kali.Linux.Teste.de.conectividade.txt)[1 Kali Linux  Teste de conectividade.txt](https://github.com/user-attachments/files/35562009/1.Kali.Linux.Teste.de.conectividade.txt)# DIOcybersecurity
# DIO | Módulo 4 — Segurança de login no Kali Linux

Aprenda a verificar a conexão com uma máquina de laboratório, identificar serviços e reconhecer tentativas de login aceitas e recusadas em FTP, DVWA e SMB.

## Antes de começar

1. No VirtualBox, ligue o **Kali Linux** e o **Metasploitable 2**. Conecte as duas máquinas virtuais à mesma rede **Somente hospedeiro (Host-only)**. Mantenha o Metasploitable 2 apenas nessa rede.
2. Na tela do **Metasploitable 2**, abra o terminal e digite `ip addr`. Procure o endereço IPv4 da interface de rede. Ignore `127.0.0.1`.
3. Abra o terminal do **Kali Linux**. Os exemplos usam `192.168.56.102`. Troque esse endereço pelo IP que você encontrou. Se o DVWA estiver em outra VM, abra o endereço dessa VM no navegador.

## 1. Testar a conexão

```bash
ping -c 3 192.168.56.102
```

O Kali envia três solicitações. Se aparecer `3 received`, recebeu três respostas. Se aparecer `0 received`, confira o IP e se as duas VMs estão ligadas e na mesma rede.

## 2. Ver quais serviços estão disponíveis

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102
```

Procure `open` na saída. Isso indica que há um serviço aceitando conexões naquela porta. A coluna `SERVICE` identifica o serviço, quando possível. Neste laboratório, as portas de interesse são 21 (FTP), 22 (SSH), 80 (web) e 139 ou 445 (SMB).

## 3. Testar o login FTP

```bash
ftp 192.168.56.102
```

Quando o programa pedir, digite o usuário e a senha da conta de teste fornecida no laboratório. Compare uma tentativa com senha errada e outra com a senha correta.

| Resposta | O que significa |
|---|---|
| `220` | O servidor respondeu e está pronto para receber o login. |
| `530` | O login foi recusado neste teste. |
| `230` | O login foi aceito. |

Digite `quit` para fechar a sessão.

Código: 1 Kali Linux  Conectividade e verificação de serviços
[1 Kali Linux  Teste de conectividade.txt](https://github.com/user-attachments/files/35562072/1.Kali.Linux.Teste.de.conectividade.txt)
ping -c 3 192.168.56.102
[Uploading 2 Kali Linux  Identinmap -sV -p 21,22,80,445,139 192.168.56.192ficação de serviços com Nmap.txt…]()
[Uploading 3 Kali Linux  Coftp 192.168.56.192nexão ao serviço FTP.txt…]()





## 4. Testar o login web no DVWA

1. No navegador do Kali, abra a página do DVWA indicada no seu laboratório.
2. Faça um login com a conta de teste e uma senha errada. Anote a mensagem e o horário.
3. Repita com a senha correta. Verifique se você entrou na área autenticada e compare com o resultado anterior.

Se houver logs de autenticação, confira os dois horários. O código HTTP `200` pode aparecer mesmo quando o login é recusado.

Código: 


## 5. Conferir os compartilhamentos SMB

Troque `USUARIO_DE_TESTE` pelo nome da conta autorizada do laboratório.

```bash
smbclient -L //192.168.56.102 -U USUARIO_DE_TESTE
```

Digite a senha quando solicitada. Anote os nomes dos compartilhamentos listados e compare com os que a conta deveria visualizar.

Código: 


## O que a aula demonstra

O **Medusa** é apresentado no treinamento para ilustrar tentativas automatizadas de autenticação. Na **força bruta**, várias senhas são tentadas. No **password spraying**, uma ou poucas senhas são tentadas em várias contas.

| Serviço | Como reduzir o risco |
|---|---|
| FTP | Desativar o FTP legado quando possível e usar SFTP para transferências. |
| Web | Limitar a frequência de tentativas e monitorar falhas repetidas. |
| SMB | Restringir o acesso à rede necessária e revisar permissões de compartilhamento. |

Código: 


## Referências

- [Material do desafio DIO](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Manual do Nmap](https://nmap.org/book/)
- [OWASP — Autenticação](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Password Spraying](https://attack.mitre.org/techniques/T1110/003/)

## Recursos Úteis

Slide: Criando um Ataque Brute Force de senhas com Medusa e Kali Linux

## Documentações Oficiais

Kali Linux – Site Oficial
DVWA – Damn Vulnerable Web Application
Medusa – Documentação
Nmap – Manual Oficial

## Materiais Complementares sobre GitHub

GitHub Quick Start – Repositório com links para aulas de Git e GitHub
GitBook: Formação GitHub Certification – Material textual sobre GitHub
Documentação do GitHub – Guia completo para uso do GitHub
GitHub Markdown – Guia de sintaxe de Markdown
