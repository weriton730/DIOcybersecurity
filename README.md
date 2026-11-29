# DIOcybersecurity
# DIO | Segurança de autenticação no Kali Linux

Projeto documental do Módulo 4 sobre força bruta em FTP e formulários web, enumeração SMB e password spraying. O estudo usa as anotações do treinamento para descrever o laboratório, definir evidências e propor controles.

## Ambiente de referência

| Componente | Função |
|---|---|
| Kali Linux | Estação de diagnóstico e validação manual |
| Metasploitable 2 | VM de laboratório para análise de FTP e SMB |
| DVWA | Aplicação web de treinamento para comparar respostas de login |
| VirtualBox | Rede *host-only* compartilhada pelas duas VMs |

No VirtualBox, associe as duas VMs à mesma rede *host-only*. Durante a prática, mantenha a VM vulnerável apenas nessa rede. Na console de cada VM, use `ip -br addr` para registrar seu IP. As anotações usam `192.168.56.102` e `192.168.56.192`. Confirme a associação de cada endereço antes de interpretar os testes.

## 1. Conectividade e inventário

```bash
read -r -p 'IP da VM de laboratório: ' alvo
ping -c 3 "$alvo"
nmap -sV -p 21,22,80,139,445 "$alvo"
```

O ping mede a resposta ICMP. O Nmap verifica as portas TCP associadas a FTP (21), SSH (22), HTTP (80), NetBIOS (139) e SMB (445), e tenta identificar o serviço nas portas abertas. Registre IP, estado e serviço identificado.

## 2. FTP

Use `ftp "$alvo"` e faça um login manual com uma conta de teste autorizada. Compare uma tentativa com senha incorreta e uma válida. O código 220 indica que o serviço está pronto, 530 indica falha de autenticação ou sessão ainda não autenticada e 230 indica login aceito. Use `quit` para sair.

A aula aborda como o Medusa automatiza o teste de combinações de credenciais. Na análise defensiva, correlacione falhas repetidas, endereço de origem e eventual login aceito. Em produção, priorize SFTP quando houver necessidade de transferência de arquivos e desative o FTP legado quando possível.

## 3. Formulário web (DVWA)

Abra o formulário no navegador e compare um login manual inválido com um válido, usando uma conta de teste. Registre o horário, a resposta apresentada e o desfecho no log de autenticação. HTTP 200 indica que a requisição foi atendida e pode aparecer nos dois casos.

Uma resposta defensiva combina limitação de tentativas, mensagens genéricas de erro e alertas para falhas repetidas. Registre o resultado de autenticação sem armazenar senhas.

## 4. SMB e password spraying

```bash
read -r -p 'Conta SMB autorizada: ' conta
smbclient -L "//$alvo" -U "$conta"
```

O cliente solicita a senha e lista os compartilhamentos apresentados à conta. Compare a lista com as permissões esperadas. Password spraying testa uma ou poucas senhas em várias contas. Por isso, a análise deve correlacionar falhas entre contas e por intervalo de tempo. Revise permissões, restrinja o acesso SMB à rede necessária e investigue sucessos após sequências de falha.

## Evidências

| Cenário | Evidência a coletar | Estado |
|---|---|---|
| Conectividade | Endereços das VMs e saída do ping | A registrar |
| Inventário | Portas, estados e serviços identificados | A registrar |
| FTP | Respostas e logs de login recusado e aceito | A registrar |
| Web | Resultado no formulário e evento de autenticação | A registrar |
| SMB | Compartilhamentos apresentados e logs disponíveis | A registrar |

Registre data, horário, serviço, IP e resultado em cada teste. Capturas opcionais podem ser adicionadas em `images/` com senhas e outros dados sensíveis ocultados. Os resultados acima são critérios de verificação. O repositório apresenta o estudo e o roteiro documental.

## Referências

- [Material do desafio DIO](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Nmap — Manual](https://nmap.org/book/)
- [MITRE ATT&CK — Password Guessing](https://attack.mitre.org/techniques/T1110/001/)
- [MITRE ATT&CK — Password Spraying](https://attack.mitre.org/techniques/T1110/003/)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
