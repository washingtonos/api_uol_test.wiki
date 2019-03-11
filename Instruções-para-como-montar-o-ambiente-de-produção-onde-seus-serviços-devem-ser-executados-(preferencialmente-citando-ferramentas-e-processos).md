# Heroku - Serviço em Cloud

Com a utilização de PaaS, para um ambiente de produção utilizando os serviços disponíveis de banco (postgree), alguns outros para monitoramento da vida útil dos fluxos (consultas SQL, fluxo HTTP) utilização de Retrace, Ou também, utilizar  Spring Actuator(um sub projeto do Spring Boot), que expõe serviços http e endpointsJMX que ajudam a monitorar a saúde do seu APP.

O próprio heroku faz o controle de tráfego de entrada em múltiplos acessos para seu APP. 

Após configuração dos profiles na ferramenta podemos melhorar a API e já deixar disponível, o heroku faz build e deploy da aplicação a cada commit.

Essa foi a forma que eu utilizei para deixar essa aplicação disponível online para a realização dos testes.