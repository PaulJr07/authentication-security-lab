# Authentication Security Lab

## Sobre o projeto

Este repositório documenta atividades práticas de segurança da informação realizadas em um laboratório virtualizado, com foco na análise de mecanismos de autenticação e identificação de possíveis falhas de segurança em serviços de rede e aplicações Web.

As atividades foram desenvolvidas a partir de conteúdos educacionais da plataforma DIO, com execução prática e documentação dos testes em ambiente controlado.

O objetivo é consolidar conhecimentos fundamentais de segurança ofensiva e análise de eventos relevantes para a atuação em um ambiente de Security Operations Center (SOC).

## Objetivos do laboratório

- Compreender o funcionamento de diferentes mecanismos de autenticação.
- Identificar informações expostas por serviços de rede.
- Realizar testes controlados de descoberta de credenciais.
- Verificar permissões de acesso a recursos compartilhados.
- Analisar riscos relacionados a credenciais fracas e configurações inseguras.
- Documentar evidências e propor medidas de mitigação.

## Ambiente utilizado

| Componente | Descrição |
|---|---|
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Rede | Host-Only |
| IP do Kali Linux | `192.168.56.106` |
| IP do Metasploitable 2 | `192.168.56.105` |

O ambiente foi configurado em uma rede isolada para permitir a realização dos testes de forma controlada.

## Ferramentas utilizadas

- **Nmap:** identificação de serviços e portas disponíveis.
- **Medusa:** automação de tentativas de autenticação.
- **Hydra:** testes automatizados de autenticação em aplicações Web.
- **enum4linux:** enumeração de informações disponibilizadas pelo SMB.
- **smbclient:** acesso e verificação de compartilhamentos SMB.
- **Navegador Web:** análise de formulários e requisições HTTP.
- **Terminal Bash:** execução dos comandos e organização das evidências.

## Cenários desenvolvidos

### 01 — FTP Authentication

Análise do serviço FTP, identificação da versão, testes controlados de descoberta de credenciais e validação manual da autenticação.

**Principais atividades:**
- Identificação do serviço FTP com Nmap.
- Análise do banner do serviço.
- Utilização de wordlists com Medusa.
- Validação manual das credenciais identificadas.

**Relatório:** [Acessar relatório FTP](01-ftp-authentication/report.md)

### 02 — DVWA Web Authentication

Análise do formulário de autenticação da aplicação DVWA, observação das requisições HTTP e realização de testes controlados com Hydra.

**Principais atividades:**
- Análise do formulário de login.
- Inspeção dos parâmetros enviados na requisição HTTP.
- Utilização de wordlists com Hydra.
- Validação manual da autenticação.

**Relatório:** [Acessar relatório DVWA](02-dvwa-web-authentication/report.md)

### 03 — SMB Authentication

Análise do serviço SMB, enumeração de usuários e compartilhamentos, verificação de acesso anônimo e validação de permissões após autenticação.

**Principais atividades:**
- Enumeração com enum4linux.
- Identificação de compartilhamentos com smbclient.
- Verificação de acesso anônimo.
- Tentativas controladas de descoberta de credenciais com Medusa.
- Validação manual de autenticação.
- Transferência e leitura de arquivo disponibilizado no compartilhamento.

**Relatório:** [Acessar relatório SMB](03-smb-authentication/report.md)

## Estrutura do repositório

```text
authentication-security-lab/
├── 00-lab-environment/
│   └── evidencias/
├── 01-ftp-authentication/
│   ├── evidencias/
│   └── report.md
├── 02-dvwa-web-authentication/
│   ├── evidencias/
│   └── report.md
├── 03-smb-authentication/
│   ├── evidencias/
│   └── report.md
├── images/
├── reports/
├── METHODOLOGY.md
├── SECURITY.md
└── README.md
```

## Aprendizados

Durante as atividades, foram praticados conceitos relacionados a:

- Reconhecimento e enumeração de serviços.
- Protocolos FTP, HTTP e SMB.
- Autenticação e validação de credenciais.
- Análise de requisições HTTP.
- Identificação de permissões em compartilhamentos.
- Utilização de ferramentas de segurança em ambiente controlado.
- Análise de riscos e recomendações de mitigação.
- Organização e documentação de evidências técnicas.

## Aviso de segurança

Este projeto possui finalidade exclusivamente educacional. Todos os testes foram realizados em ambiente virtualizado e isolado, utilizando máquinas destinadas à prática de segurança da informação.

As ferramentas e técnicas apresentadas não devem ser utilizadas contra sistemas, redes ou aplicações sem autorização explícita.

## Autor

Projeto desenvolvido como parte do meu processo de aprendizado prático em Segurança da Informação, com foco na construção de conhecimentos para atuação na área de SOC (Security Operations Center).
