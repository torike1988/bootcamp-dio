# Laboratório de Cibersegurança — Auditoria de Autenticação

Projeto final do Santander Bootcamp de Cibersegurança — DIO.

## Objetivo e escopo
Estudar autenticação em FTP, aplicações web e SMB, interpretar resultados de ferramentas de segurança e propor controles defensivos. Os testes foram restritos às máquinas virtuais do laboratório próprio, em rede Host-only (somente hospedeiro), sem autorização para extrapolar esse ambiente.

## Ambiente
| Componente | Configuração |
|---|---|
| Virtualização | Oracle VirtualBox |
| Estação de testes | Kali Linux |
| Alvo de laboratório | Metasploitable 2 — 192.168.56.103 |
| Aplicação web | DVWA |
| Rede | Host-only |
| Ferramentas | Nmap e Medusa 2.3 |

A conectividade foi validada antes dos testes. A configuração inicial da rede apresentou VERR_INTNET_FLT_IF_NOT_FOUND, posteriormente resolvido.

## 1. Reconhecimento de serviços
Comandos estudados e utilizados para identificação de serviços:

```bash
nmap -sV 192.168.56.103
```

| Porta TCP | Serviço identificado |
|---|---|
| 21 | vsftpd 2.3.4 |
| 80 | Apache 2.2.8 |
| 139 e 445 | Samba 3.x–4.x (estimativa do Nmap) |
| 2121 | ProFTPD 1.3.1 |

![Reconhecimento](images/01-nmap.png)
![Continuação](images/02-nmap.png)

## 2. Estudo do Medusa
A versão instalada foi identificada como 2.3. Foram consultados os módulos FTP (2.1), web-form (2.1) e smbnt (3.0).

```bash
medusa -d
medusa -M ftp -q
medusa -M web-form -q
medusa -M smbnt -q
```

`-d` lista módulos, `-M` seleciona um módulo e `-q` consulta sua documentação específica. A disponibilidade de um módulo não comprova a execução bem-sucedida de um teste.

![Módulos](images/03-medusa-modulos.png)
[Documentação FTP](images/05-medusa-ftp.png) · [Documentação web](images/07-medusa-web.png) · [Documentação SMB](images/08-medusa-smb.png)

## 3. FTP — validação de autenticação
Foi realizada uma conexão manual com uma conta conhecida do laboratório:

```bash
ftp 192.168.56.103
```

O servidor respondeu com `220`, solicitou a senha com `331` e confirmou a autenticação com `230 Login successful`. O teste comprova acesso com credencial conhecida, não descoberta automatizada de senha.

![FTP](images/11-ftp-login.png)

## 4. DVWA — análise de falsos positivos
Foi reproduzido um teste automatizado com o módulo HTTP do Medusa, usando listas pequenas de quatro usuários e quatro senhas de laboratório. O resultado exibiu múltiplos `ACCOUNT FOUND` e `SUCCESS`, inclusive para diferentes senhas do mesmo usuário.

![Resultado do experimento](images/12-dvwa-resultado.png)

A validação manual relatada durante o projeto mostrou que combinações inválidas foram classificadas como sucesso. A própria página DVWA apresenta uma dica com credenciais padrão.

![Página DVWA](images/13-dvwa-login.png)

Na demonstração didática de referência, foram observados avisos `Invalid method` associados a opções de formulário e de falha. Isso evidencia uma incompatibilidade de configuração naquela execução. O módulo HTTP e o módulo web-form têm propósitos distintos. A causa interna exata dos falsos positivos na execução local não foi confirmada por análise de tráfego ou código-fonte.

**Conclusão:** resposta HTTP não equivale a autenticação válida; a ordem dos registros e os contadores de progresso não comprovam a validade das credenciais. O experimento não comprovou descoberta automatizada de credenciais. A validação independente é indispensável.

## 5. SMB — estudo conceitual
O Nmap identificou serviços nas portas 139 e 445. Foi consultada a documentação do módulo smbnt, que distingue autenticação e acesso administrativo. O password spraying consiste em testar uma mesma senha em diferentes contas, diferentemente de concentrar numerosas tentativas em uma única conta. A enumeração de usuários e o teste automatizado SMB não foram executados nesta entrega.

[Documentação do módulo](images/09-medusa-smb.png) · [Interpretação de privilégios](images/10-medusa-smb.png)

## 6. Recomendações de mitigação
| Cenário | Controle recomendado | Evidência esperada em validação futura |
|---|---|---|
| FTP | Desativar FTP convencional quando possível; usar SFTP ou FTPS; remover credenciais padrão | Conexões protegidas e rejeição de credenciais inválidas |
| Web | Limitação de tentativas, MFA, senhas fortes, mensagens de erro uniformes | Bloqueio ou atraso controlado e eventos de autenticação registrados |
| SMB | Desativar SMBv1, restringir acesso de rede, revisar privilégios e políticas de autenticação | Acesso restrito e eventos de falha monitorados |
| Geral | Monitorar falhas por conta e origem, atualizar sistemas e aplicar menor privilégio | Alertas e registros auditáveis |

As medidas acima são recomendações; não foram implementadas nem validadas neste laboratório.

## 7. Resultados e limitações
- Infraestrutura, conectividade, reconhecimento e consulta de módulos concluídos.
- Autenticação manual FTP confirmada.
- Experimento automatizado web realizado, com falsos positivos identificados por validação manual relatada.
- SMB abordado conceitualmente; mitigação proposta, sem teste de eficácia.
- Não houve comprovação de descoberta automatizada de credenciais válidas.

O principal aprendizado foi a necessidade de interpretar avisos, compreender os módulos e validar resultados antes de concluir que existe uma vulnerabilidade. A entrega adota a modalidade flexível prevista no desafio.

## Referências para estudo
- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [Nmap](https://nmap.org/book/)
- [DVWA](https://github.com/digininja/DVWA)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)
