# Cenário 01 — Teste de Autenticação FTP

## 1. Objetivo

Meu objetivo foi identificar possíveis vulnerabilidades na etapa de autenticação do serviço FTP, realizando tentativas automatizadas e controladas de descoberta de credenciais no host alvo (Metasploitable 2).

## 2. Ambiente utilizado

- **Máquina que realizou os testes:** Kali Linux.
- **Máquina alvo:** Metasploitable 2.
- **Virtualização:** Oracle VirtualBox.
- **Rede utilizada:** VirtualBox Host-Only.
- **IP do Kali Linux:** 192.168.56.106.
- **IP do Metasploitable 2:** 192.168.56.105.
- **Serviço analisado:** FTP, porta 21.
- **Versão identificada:** vsftpd 2.3.4.

## 3. Ferramentas utilizadas

- **Nmap:** utilizado para identificar os serviços e suas versões.
- **Medusa:** utilizada para realizar tentativas automatizadas e controladas de autenticação.
- **Cliente FTP:** utilizado para validar manualmente a credencial encontrada durante os testes.

## 4. Métodos e execução

### 4.1 Identificação do serviço

Comecei realizando uma varredura para identificar os serviços disponíveis e suas respectivas versões. Para isso, selecionei algumas portas que seriam analisadas no host alvo.

Foi identificado o serviço FTP na porta 21, utilizando a versão vsftpd 2.3.4.

**Evidência:** `01-nmap-service-detection.png`

### 4.2 Verificação do banner FTP

Realizei uma tentativa de conexão ao serviço FTP para verificar sua disponibilidade e obter uma resposta do servidor, como o banner de identificação.

O serviço retornou a seguinte resposta:

`220 (vsFTPd 2.3.4)`

Com essa resposta, foi possível confirmar que o serviço estava acessível e identificar sua versão antes de iniciar os testes de autenticação.

**Evidência:** `02-ftp-service-banner.png`

### 4.3 Criação das listas de autenticação

Criei uma lista de usuários e outra de senhas para utilizar nos testes automatizados de autenticação por meio da ferramenta Medusa.

Essas listas foram utilizadas para verificar se alguma combinação de usuário e senha permitiria acesso ao serviço FTP.

**Evidência:** `03-ftp-wordlists.png`

### 4.4 Teste de autenticação com Medusa

A ferramenta Medusa foi utilizada com o módulo FTP para testar combinações de usuários e senhas contra o serviço identificado.

Durante as tentativas automatizadas, utilizando as listas preparadas, foi encontrada uma combinação de credenciais válida:

- **Usuário:** msfadmin
- **Senha:** [A SENHA FOI OCULTADA POR SEGURANÇA]

**Evidência:** `04-ftp-medusa-result.png`

### 4.5 Validação manual

Depois, realizei uma tentativa manual de autenticação no serviço FTP utilizando as credenciais encontradas pela Medusa. O objetivo foi verificar se realmente conseguiria acessar o serviço da máquina alvo.

O servidor retornou a seguinte resposta:

`230 Login successful`

Esse resultado confirmou que as credenciais encontradas pela ferramenta Medusa, utilizando as listas preparadas, realmente permitiam a autenticação no serviço FTP.

**Evidência:** `05-ftp-manual-validation.png`

## 5. Resultados obtidos

O teste demonstrou que:

- O serviço FTP estava acessível pela rede do laboratório.
- Foi possível identificar a versão do serviço por meio do banner.
- A ferramenta Medusa identificou uma combinação válida de usuário e senha.
- A autenticação foi confirmada manualmente com sucesso.

A credencial identificada permitiu autenticação no serviço FTP. Embora, somente resultado, não comprova a existência de privilégios administrativos ou acesso root no sistema operacional.

## 6. Análise de segurança

A identificação de credenciais válidas demonstra uma fragilidade no controle de autenticação do serviço FTP, principalmente em relação à utilização de senhas previsíveis.

Também foi possível observar que o FTP tradicional não oferece criptografia por padrão para proteger credenciais e dados durante a transmissão. Dessa forma, as informações podem ser capturadas por agentes maliciosos capazes de monitorar o tráfego da rede.

A exposição do serviço e a utilização de credenciais fracas ou previsíveis aumentam os riscos de acesso não autorizado.

## 7. Recomendações de mitigação

- Substituir o FTP tradicional por SFTP (SSH File Transfer Protocol), que utiliza o protocolo SSH, ou FTPS (FTP Secure), que utiliza criptografia TLS.
- Utilizar senhas longas, fortes e exclusivas para cada conta.
- Desabilitar contas desnecessárias ou não utilizadas.
- Restringir o acesso ao serviço por meio de regras de firewall.
- Monitorar tentativas de autenticação malsucedidas.
- Implementar mecanismos de bloqueio ou limitação de tentativas excessivas.
- Manter o serviço atualizado e revisar suas configurações de segurança.

## 8. Sobre o laboratório utilizado

Essas práticas controladas foram realizadas em um ambiente educacional, utilizando máquinas virtuais e uma máquina alvo intencionalmente vulnerável (Metasploitable 2).

Os resultados obtidos durante os testes representam apenas o comportamento observado nesse ambiente de estudo, não sendo uma demonstração de uma avaliação real de segurança em ambiente de produção.

A atividade foi desenvolvida acompanhando o laboratório da plataforma DIO, com foco na compreensão das ferramentas, dos processos de autenticação e da análise dos resultados.

## 9. Conclusão

Esse cenário me permitiu compreender como realizar a identificação de serviços disponíveis na rede, nesse caso o FTP, verificar sua exposição e avaliar a segurança do processo de autenticação de forma controlada.

A validação manual da credencial identificada demonstrou a importância de verificar os resultados das ferramentas e compreender como tentativas automatizadas podem facilitar a descoberta de credenciais por atacantes.

Esse processo também reforçou a importância de avaliar a segurança dos nossos sistemas, utilizar protocolos seguros, desabilitar serviços desnecessários e revisar as boas práticas de segurança, como a utilização de senhas fortes e o controle dos serviços expostos na rede.
