# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto desenvolvido para o **Bootcamp Santander Cibersegurança — Do Zero à Prática**, da DIO.

> ⚠️ **Uso ético e educacional:** toda a simulação foi realizada em laboratório controlado e isolado, com serviços locais de teste acessíveis apenas em `127.0.0.1` (localhost). Nenhum sistema real ou de terceiros foi acessado.

## Objetivo

Simular ataques de força bruta e password spraying com a ferramenta **Medusa** contra serviços FTP e SMB de um ambiente vulnerável de laboratório, documentando o processo, os resultados e as medidas de mitigação. O roteiro segue o desafio da DIO, que propõe o laboratório com Kali Linux e Metasploitable 2; aqui o ambiente foi adaptado para serviços locais equivalentes (vsftpd e Samba) em máquina Linux isolada, mantendo as mesmas ferramentas, comandos e conceitos.

## Conceitos trabalhados

- **Força bruta (brute force):** tentativa sistemática de muitas combinações de senha para uma conta.
- **Password spraying:** tentativa de poucas senhas comuns contra muitas contas, para reduzir bloqueios por tentativas.
- **Credential stuffing:** reuso de credenciais vazadas em outros serviços.
- **Wordlists:** listas de usuários e senhas comuns usadas na simulação.
- **Enumeração de serviços:** identificação de serviços expostos (FTP e SMB) antes do ataque.

## Ambiente de laboratório

| Componente | Descrição |
|---|---|
| Ambiente | Linux isolado, serviços apenas em localhost (`127.0.0.1`) |
| Serviço FTP | vsftpd 3.0.5 (porta 21) |
| Serviço SMB | Samba smbd (porta 445), compartilhamento `lab` |
| Conta de teste | usuário `admin` com senha fraca, criada só para o laboratório |
| Ferramentas | Medusa v2.2, Nmap 7.94, smbclient |

## Passo a passo

### 1. Descoberta e enumeração dos serviços

```bash
nmap -sT -sV -p 21,445 127.0.0.1
```

Os dois serviços foram identificados abertos: FTP (vsftpd 3.0.5) e SMB (Samba).

![Enumeração com Nmap](evidencias/01-nmap.png)

### 2. Criação das wordlists

Foram criados arquivos com usuários e senhas comuns de laboratório:

- `wordlists/usuarios.txt` (10 usuários)
- `wordlists/senhas.txt` (12 senhas)

### 3. Simulação com o Medusa — serviço FTP

```bash
medusa -h 127.0.0.1 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -f
```

A credencial fraca foi encontrada na 6ª tentativa de senha do primeiro usuário testado:

```
ACCOUNT FOUND: [ftp] Host: 127.0.0.1 User: admin Password: admin123 [SUCCESS]
```

![Medusa contra o FTP](evidencias/02-medusa-ftp.png)

### 4. Simulação com o Medusa — serviço SMB

```bash
medusa -h 127.0.0.1 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt -f
```

A mesma credencial fraca também foi aceita no SMB, demonstrando o risco de reutilização de senhas entre serviços:

```
ACCOUNT FOUND: [smbnt] Host: 127.0.0.1 User: admin Password: admin123 [SUCCESS]
```

![Medusa contra o SMB](evidencias/03-medusa-smb.png)

### 5. Validação do acesso encontrado

```bash
smbclient -L 127.0.0.1 -U admin
smbclient //127.0.0.1/lab -U admin -c ls
```

Com a credencial descoberta, foi possível listar os compartilhamentos e o conteúdo do compartilhamento `lab`, confirmando o acesso.

![Validação do acesso com smbclient](evidencias/04-validacao-acesso.png)

As saídas completas dos comandos também estão salvas em texto na pasta `evidencias/`.

## Resultados

- Serviços enumerados: **FTP (21/tcp)** e **SMB (445/tcp)**.
- Credencial encontrada nos dois serviços: **`admin` / `admin123`**, presente nas wordlists de senhas comuns.
- A descoberta ocorreu logo nas primeiras tentativas, sem nenhum bloqueio ou alerta do servidor.
- A mesma senha era reutilizada no FTP e no SMB: comprometido um serviço, o outro caiu junto.

## Análise

O laboratório demonstra que senhas fracas, previsíveis ou reutilizadas, combinadas com serviços expostos sem limite de tentativas, permitem o acesso indevido em pouco tempo. Em um cenário corporativo mal configurado, o mesmo vetor pode ser usado para movimentação lateral e vazamento de dados.

## Mitigações recomendadas

- Senhas fortes, longas e únicas para cada serviço, com gerenciador de senhas.
- Autenticação multifator (MFA) em todos os acessos.
- Bloqueio temporário e limite de tentativas de login (rate limiting / lockout).
- Monitoramento e alertas para múltiplas falhas de autenticação.
- Desativar serviços desnecessários e restringir o acesso por rede/firewall.
- Política de troca de senhas padrão e auditoria periódica de contas.

## Conclusão

A simulação evidenciou, de forma controlada e ética, como ataques de força bruta e password spraying exploram credenciais fracas — e como medidas simples de defesa reduzem drasticamente esse risco.

## Referências

- DIO — Bootcamp Santander Cibersegurança: https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica
- Repositório de apoio do instrutor: https://github.com/digitalinnovationone/ciberseguranca
- Kali Linux: https://www.kali.org/
- Medusa: http://www.foofus.net/goons/jmk/medusa/medusa.html
