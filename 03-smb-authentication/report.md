# Cenário 03 — Análise de autenticação e compartilhamentos SMB

## 1. Objetivo

Nesta atividade, busquei identificar quais informações e recursos estavam disponíveis no serviço SMB da nossa máquina alvo. Comecei a investigação realizando uma enumeração para coletar informações úteis, como usuários e recursos compartilhados.

Depois, investiguei os usuários identificados e verifiquei se existiam compartilhamentos que poderiam ser acessados sem a necessidade de autenticação. Em seguida, realizei tentativas automatizadas e controladas de descoberta de credenciais utilizando a ferramenta Medusa e listas de usuários e senhas.

Após conseguir autenticação, verifiquei quais compartilhamentos, diretórios e arquivos estavam disponíveis para a conta identificada.

## 2. Ambiente

- **Máquina atacante:** Kali Linux
- **Máquina alvo:** Metasploitable 2
- **Rede:** VirtualBox Host-Only
- **IP do Kali Linux:** 192.168.56.106
- **IP do Metasploitable 2:** 192.168.56.105
- **Serviço analisado:** SMB (Server Message Block), disponibilizado pelo Samba.

## 3. Ferramentas utilizadas

- enum4linux: ferramenta de enumeração de informações do serviço SMB.
- smbclient: cliente utilizado para acessar e testar compartilhamentos SMB.
- Medusa: ferramenta utilizada para automatizar tentativas de autenticação.
- Terminal Bash do Kali Linux.

## 4. Metodologia

Inicialmente, realizei a enumeração do serviço utilizando a ferramenta enum4linux. A ferramenta retornou informações importantes sobre o ambiente, incluindo usuários e recursos disponibilizados pelo serviço SMB.

Depois, utilizei o smbclient para verificar quais compartilhamentos poderiam ser listados sem a necessidade de autenticação. Durante esse teste, foram identificados os seguintes compartilhamentos: `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.

Também realizei uma verificação específica no compartilhamento `tmp`, conseguindo listar seu conteúdo sem fornecer credenciais.

Em seguida, utilizei a ferramenta Medusa para realizar tentativas automatizadas e controladas de descoberta de credenciais. Para isso, utilizei duas wordlists: uma contendo nomes de usuários e outra contendo senhas.

Durante os testes, a ferramenta identificou uma combinação de credenciais válida para o usuário `msfadmin`.

Após esse resultado, realizei uma tentativa manual utilizando o smbclient para confirmar a autenticação e verificar quais recursos estavam disponíveis para essa conta.

## 5. Resultados

Durante a investigação, identifiquei que o serviço SMB permitia a listagem de compartilhamentos sem autenticação e também a visualização do conteúdo do compartilhamento `tmp`.

Posteriormente, após a identificação e validação da credencial `msfadmin`, consegui acessar o compartilhamento correspondente à conta e listar seus arquivos e diretórios.

Durante essa análise, identifiquei arquivos como `.profile`, `.bash_history` e `.mysql_history`.

Para verificar se seria possível acessar o conteúdo de um desses arquivos, realizei a transferência do arquivo `.profile` para a máquina Kali Linux. Depois, consegui visualizar seu conteúdo localmente.

Esse resultado comprovou que a conta autenticada possuía permissão para ler e transferir aquele arquivo pelo compartilhamento SMB.

## 6. Conclusão e recomendações de mitigação

Com essa atividade, compreendi a importância de manter apenas os serviços necessários disponíveis em um ambiente e de implementar controles de segurança em todos os recursos compartilhados, evitando a exposição de informações que possam ser úteis para possíveis atacantes.

Os testes demonstraram riscos relacionados à exposição de informações por enumeração, acesso anônimo a compartilhamentos e utilização de credenciais que permitiram acesso a arquivos.

Como medidas de mitigação, recomendo:

- Manter o Samba atualizado e utilizar versões suportadas.
- Utilizar SMB 3 com criptografia, quando disponível e aplicável.
- Utilizar senhas longas, fortes e exclusivas.
- Desabilitar o acesso anônimo quando não for necessário.
- Manter disponíveis apenas os serviços e compartilhamentos essenciais.
- Implementar o princípio do menor privilégio, concedendo aos usuários somente as permissões necessárias para suas atividades.
- Monitorar tentativas de autenticação e acessos aos compartilhamentos.
