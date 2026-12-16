# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

Projeto desenvolvido para o **Bootcamp Santander Cibersegurança — Do Zero à Prática**, da DIO.

> 🚧 **Status:** estrutura e documentação preparadas; evidências do laboratório em coleta.

> ⚠️ **Uso ético e educacional:** toda a simulação foi realizada em laboratório controlado, com máquinas virtuais próprias (Kali Linux e Metasploitable 2) em rede interna/host-only. Nenhum sistema real ou de terceiros foi acessado.

## Objetivo

Simular ataques de força bruta e password spraying com a ferramenta **Medusa**, a partir do Kali Linux, contra serviços de uma máquina vulnerável de laboratório (Metasploitable 2), documentando o processo, os resultados e as medidas de mitigação.

## Conceitos trabalhados

- **Força bruta (brute force):** tentativa sistemática de muitas combinações de senha para uma conta.
- **Password spraying:** tentativa de poucas senhas comuns contra muitas contas, para reduzir bloqueios por tentativas.
- **Credential stuffing:** reuso de credenciais vazadas em outros serviços.
- **Wordlists:** listas de usuários e senhas comuns usadas na simulação.
- **Enumeração de serviços:** identificação de serviços expostos (ex.: FTP e SMB) antes do ataque.

## Ambiente de laboratório

| Componente | Descrição |
|---|---|
| Máquina atacante | Kali Linux (VM) |
| Máquina alvo | Metasploitable 2 (VM vulnerável de treino) |
| Rede | Interna / host-only, isolada da internet |
| Ferramentas | Medusa, Nmap, smbclient |

- IP da máquina alvo no laboratório: `[PREENCHER COM O IP DO LAB]`
- IP da máquina atacante no laboratório: `[PREENCHER COM O IP DO LAB]`

## Passo a passo

### 1. Descoberta e enumeração dos serviços

```bash
nmap -sV <IP_DO_ALVO>
```

Evidência: `evidencias/01-nmap.png`

### 2. Criação das wordlists

Foram criados arquivos com usuários e senhas comuns de laboratório:

- `wordlists/usuarios.txt`
- `wordlists/senhas.txt`

### 3. Simulação com o Medusa — serviço FTP

```bash
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

Evidência: `evidencias/02-medusa-ftp.png`

### 4. Enumeração SMB e password spraying

```bash
nmap -p 445 --script smb-enum-users <IP_DO_ALVO>
medusa -h <IP_DO_ALVO> -U wordlists/usuarios.txt -P wordlists/senhas.txt -M smbnt
```

Evidência: `evidencias/03-medusa-smb.png`

### 5. Validação do acesso encontrado

```bash
smbclient -L <IP_DO_ALVO> -U <USUARIO_ENCONTRADO>
```

Evidência: `evidencias/04-validacao-acesso.png`

## Resultados

`[PREENCHER APÓS A EXECUÇÃO NO LABORATÓRIO: quais credenciais fracas foram encontradas, em quais serviços, e em quanto tempo]`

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
