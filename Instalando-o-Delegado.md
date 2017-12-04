Primeiramente, substitua o diretório "db" original do Issues Monitoring pelo fornecido junto ao Delegado:

`rm -r ~/IssuesMonitoring/server/db/`

`cp ./DelegateFiles/db/ ~/IssuesMonitoring/server/`


Então, adicione controller, model e view do Delegado:

`cp ./DelegateFiles/controller/delegate.py ~/IssuesMonitoring/server/controllers`

`cp ./DelegateFiles/model/delegate.py ~/IssuesMonitoring/server/views`

`cp ./DelegateFiles/view/delegate.py ~/IssuesMonitoring/server/models`


Agora, proceda com o procedimento de instalação convencional do Issues Monitoring.


Um arquivo de teste de funcionalidades do Delegado encontra-se disponível em `DelegateFiles/test_endpoints` para simular requisições do IssuesAppthenticator.
Uma demonstração completamente funcional do Issues Monitoring com suporte ao Delegado encontra-se em `./IssuesMonitoringWithDelegate`.
