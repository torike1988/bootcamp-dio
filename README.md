# Laboratório de Cibersegurança — Kali Linux e Medusa

Projeto final do Santander Bootcamp de Cibersegurança — DIO.

## Objetivo

Estudar ataques de força bruta em FTP, formulários web e SMB, utilizar ferramentas de auditoria de autenticação em ambiente controlado, interpretar os resultados e propor medidas de prevenção.

## 1. Configuração do ambiente

| Componente | Configuração |
| --- | --- |
| Virtualização | Oracle VirtualBox |
| Máquina de testes | Kali Linux |
| Máquina vulnerável | Metasploitable 2 (192.168.56.103) |
| Aplicação web | DVWA |
| Rede | Host-only (somente hospedeiro) |
| Ferramentas | Nmap e Medusa 2.3 |

As duas máquinas virtuais foram configuradas na mesma rede Host-only. A conectividade foi validada antes dos testes, realizados exclusivamente no laboratório próprio.

## 2. Reconhecimento dos serviços

Foi utilizado o Nmap para identificar portas abertas e versões dos serviços.

```bash
nmap -sV 192.168.56.103
```

| Porta TCP | Serviço identificado |
| --- | --- |
| 21 | FTP — vsftpd 2.3.4 |
| 80 | HTTP — Apache 2.2.8 |
| 139 e 445 | SMB — Samba 3.x–4.x (estimativa do Nmap) |
| 2121 | FTP — ProFTPD 1.3.1 |

![Reconhecimento com Nmap](images/01-nmap.png)

## 3. Estudo do Medusa

Foram consultados os módulos disponíveis e a documentação dos módulos FTP, web-form e smbnt.

```bash
medusa -d
medusa -M ftp -q
medusa -M web-form -q
medusa -M smbnt -q
```

O parâmetro `-d` lista os módulos, `-M` seleciona o módulo e `-q` consulta sua documentação.

## 4. FTP — validação de acesso e estudo de força bruta

A força bruta consiste em realizar tentativas sistemáticas de autenticação. Um ataque de dicionário utiliza uma lista de senhas candidatas. Neste cenário, foi realizada a validação manual de acesso FTP com uma conta conhecida do laboratório.

```bash
ftp 192.168.56.103
```

O servidor retornou o código `331`, solicitando a senha, e `230 Login successful`, confirmando a autenticação.

![Autenticação FTP](images/11-ftp-login.png)

**Resultado:** acesso FTP confirmado. O teste automatizado de força bruta em FTP não foi realizado.

## 5. DVWA — teste de autenticação web

Foi realizado um teste automatizado com o módulo HTTP do Medusa no ambiente DVWA, utilizando os arquivos `users.txt` e `pass.txt`, contendo quatro usuários e quatro senhas de laboratório, respectivamente. O comando utilizado está registrado na captura do experimento. O módulo selecionado foi `http`, e não `web-form`.

A ferramenta apresentou registros `ACCOUNT CHECK` (tentativa de autenticação) e `ACCOUNT FOUND [SUCCESS]` (resultado classificado como sucesso).

![Resultado do teste web](images/12-dvwa-resultado.png)

A validação manual mostrou que combinações inválidas também receberam a indicação de sucesso. A página de login do DVWA apresenta as credenciais padrão do ambiente.

![Página de login DVWA](images/13-dvwa-login.png)

**Resultado:** foram identificados falsos positivos. O experimento não comprovou a descoberta automatizada de credenciais válidas. O aprendizado foi compreender a necessidade de validar os resultados da ferramenta por meio de acesso efetivo à aplicação. A causa exata dos falsos positivos não foi confirmada. As listas originais não foram anexadas ao repositório.

## 6. SMB — password spraying e enumeração de usuários

O password spraying consiste em testar uma mesma senha em diferentes contas. A enumeração de usuários consiste em identificar contas existentes no ambiente avaliado.

Foi estudado o módulo smbnt do Medusa e identificada a disponibilidade do serviço SMB no laboratório. A documentação do módulo diferencia mecanismos de autenticação e modos de conexão.

![Documentação do módulo SMB](images/08-medusa-smb.png)

**Resultado:** cenário abordado conceitualmente. A enumeração de usuários e o password spraying não foram executados.

## 7. Recomendações de mitigação

| Serviço | Medidas de prevenção |
| --- | --- |
| FTP | Remover credenciais padrão, utilizar senhas fortes e substituir FTP convencional por protocolos com criptografia. |
| Web | Limitar tentativas de autenticação, utilizar senhas fortes e autenticação multifator (MFA). |
| SMB | Restringir o acesso ao serviço, desativar protocolos obsoletos e monitorar falhas de autenticação. |

As medidas apresentadas são recomendações de prevenção e não foram implementadas ou testadas neste laboratório.

## 8. Conclusão

O projeto permitiu configurar um ambiente virtualizado, identificar serviços, estudar os módulos do Medusa, validar um acesso FTP e analisar um teste automatizado de autenticação web. Também foram estudados os conceitos de password spraying e medidas de prevenção.

A entrega segue a modalidade flexível prevista no desafio da DIO, combinando experiências práticas e estudo conceitual. Os resultados foram registrados de acordo com as atividades realizadas, sem apresentar testes não executados como concluídos.

## Documentações indicadas pela DIO

- [Kali Linux — Site Oficial](https://www.kali.org)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual Oficial](https://nmap.org/book/)
