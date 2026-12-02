# Cenário 02 — Automação de tentativas em formulário Web (DVWA)

## 1. Objetivo

Nesta atividade, busquei identificar possíveis falhas na etapa de autenticação de um formulário Web da aplicação DVWA (Damn Vulnerable Web Application). O objetivo foi verificar se seria possível encontrar credenciais válidas por meio de tentativas automatizadas, utilizando a ferramenta Hydra.

## 2. Ambiente

Foi utilizado o seguinte ambiente de laboratório:

- **Máquina atacante:** Kali Linux
- **Máquina alvo:** Metasploitable 2
- **Rede:** VirtualBox Host-Only
- **IP do Kali Linux:** 192.168.56.106
- **IP do Metasploitable 2:** 192.168.56.105
- **Aplicação:** DVWA (Damn Vulnerable Web Application)

## 3. Ferramentas utilizadas

- Terminal Bash do Kali Linux.
- Hydra: ferramenta utilizada para automatizar tentativas de autenticação.
- Navegador Web e ferramentas de desenvolvimento: utilizados para analisar as requisições enviadas pelo formulário.

## 4. Metodologia

Após acessar a página de autenticação do DVWA, realizei uma tentativa manual de login, que retornou a mensagem de falha na autenticação.

Em seguida, utilizei as ferramentas de desenvolvimento do navegador, na aba Network, "POST",  para analisar as informações enviadas pelo formulário ao servidor Web.

Durante essa análise, identifiquei os parâmetros utilizados na requisição HTTP, incluindo os campos `username`, `password` e `Login`. Essas informações foram importantes para compreender a estrutura da requisição e configurar corretamente o teste com o Hydra.

Após identificar os parâmetros, utilizei a ferramenta Hydra para realizar tentativas automatizadas e controladas de descoberta de credenciais. Para isso, utilizei listas de usuários e senhas (wordlists), configurando a ferramenta para testar as combinações no formulário de autenticação.

## 5. Resultados

Durante os testes, o Hydra identificou uma combinação de credenciais aparentemente válida:

- **Usuário:** admin
- **Senha:** [ CREDENCIAL OCULTADA POR SEGURANÇA ]

Para confirmar o resultado, realizei uma nova tentativa de autenticação manualmente utilizando a credencial identificada. Dessa vez, o acesso foi autorizado e consegui entrar na aplicação DVWA.

Essa validação confirmou que a combinação encontrada permitia autenticação na aplicação.

## 6. Conclusão e recomendações de mitigação

Com essa atividade, percebi como aplicações Web podem ficar vulneráveis quando não possuem controles adequados na etapa de autenticação. Mesmo utilizando uma lista de senhas comuns, foi possível identificar uma credencial válida e obter acesso à aplicação.

O impacto poderia ser ainda maior caso essa vulnerabilidade estivesse presente em um painel administrativo ou em uma aplicação com acesso a informações sensíveis, bancos de dados ou outros serviços internos.

Para reduzir esses riscos, algumas medidas de segurança são recomendadas:

- Implementar limitação de tentativas de autenticação e mecanismos contra ataques automatizados.
- Utilizar senhas longas, exclusivas e difíceis de adivinhar.
- Implementar autenticação multifator (MFA).
- Monitorar tentativas de login malsucedidas e autenticações suspeitas.
- Utilizar HTTPS para proteger os dados transmitidos entre navegador e servidor.
- Proteger os identificadores de sessão por meio de cookies configurados com atributos de segurança, como `Secure`, `HttpOnly` e `SameSite`.
- Manter a aplicação e seus componentes atualizados.

O laboratório demonstrou, na prática, a importância de controles de segurança na autenticação de aplicações Web e de mecanismos de monitoramento capazes de identificar tentativas suspeitas de acesso.

