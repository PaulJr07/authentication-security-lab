# Metodologia do Laboratório

## 1. Preparação do ambiente

Os testes foram realizados em um ambiente virtualizado utilizando Oracle VirtualBox, com Kali Linux como máquina de análise e Metasploitable 2 como máquina alvo.

Foi utilizada uma rede Host-Only para permitir a comunicação entre as máquinas virtuais em um ambiente isolado da rede externa.

### Configuração do ambiente

- Máquina de análise: Kali Linux
- Máquina alvo: Metasploitable 2
- Endereço IP do Kali Linux: `192.168.56.106`
- Endereço IP do Metasploitable 2: `192.168.56.105`
- Tipo de rede: Host-Only

## 2. Reconhecimento e identificação de serviços

Inicialmente, foram realizadas verificações para identificar serviços e portas disponíveis na máquina alvo.

O Nmap foi utilizado para identificar serviços de rede e obter informações sobre suas versões, permitindo direcionar as etapas seguintes da investigação.

## 3. Análise dos mecanismos de autenticação

Após identificar os serviços disponíveis, foram realizados testes controlados nos mecanismos de autenticação dos seguintes serviços:

### FTP

- Identificação do serviço e análise do banner.
- Preparação de listas de usuários e senhas.
- Testes automatizados de descoberta de credenciais com Medusa.
- Validação manual da autenticação utilizando cliente FTP.

### DVWA (Web)

- Acesso ao formulário de autenticação.
- Realização de tentativa manual de login.
- Análise das requisições HTTP utilizando as ferramentas de desenvolvimento do navegador.
- Identificação dos parâmetros utilizados pelo formulário.
- Testes automatizados com Hydra.
- Validação manual da credencial identificada.

### SMB

- Enumeração de usuários e informações do serviço com enum4linux.
- Identificação de compartilhamentos disponíveis.
- Verificação de acesso anônimo utilizando smbclient.
- Testes automatizados de descoberta de credenciais com Medusa.
- Validação manual da autenticação.
- Verificação de diretórios e arquivos disponíveis para a conta autenticada.
- Transferência e leitura de um arquivo para confirmar a permissão de acesso.

## 4. Validação dos resultados

Os resultados obtidos pelas ferramentas automatizadas foram submetidos a verificações manuais sempre que aplicável.

Essa etapa teve como objetivo confirmar se as credenciais identificadas realmente permitiam autenticação e quais recursos estavam disponíveis após o acesso.

Também foram diferenciadas as permissões de listagem, leitura e escrita, evitando conclusões que não fossem comprovadas durante os testes.

## 5. Registro de evidências

Durante a execução das atividades, foram capturadas evidências dos principais procedimentos e resultados.

As imagens foram organizadas em diretórios específicos para cada cenário, facilitando a consulta e a verificação das atividades realizadas.

Informações sensíveis, como senhas e identificadores de sessão, foram ocultadas nas evidências destinadas à publicação.

## 6. Análise de riscos e recomendações

Após cada cenário, foram avaliados os resultados obtidos e os possíveis riscos relacionados às configurações identificadas.

Foram consideradas medidas de mitigação, como:

- Utilização de senhas fortes e exclusivas.
- Restrição de tentativas de autenticação.
- Desabilitação de acessos anônimos desnecessários.
- Aplicação do princípio do menor privilégio.
- Atualização dos serviços e sistemas.
- Monitoramento de eventos de autenticação.
- Proteção dos dados transmitidos pela rede.

## 7. Limitações

As atividades foram realizadas em um ambiente educacional controlado, utilizando sistemas intencionalmente vulneráveis.

Os resultados representam o comportamento observado nesse laboratório e não devem ser considerados uma avaliação completa de segurança de um ambiente corporativo real.

Os testes foram limitados às atividades descritas nos relatórios individuais de cada cenário.
