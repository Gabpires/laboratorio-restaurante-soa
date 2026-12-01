# Registro do laboratório

## 30/11/2026 — Verificação do Tomcat e do WSDL de mesas

A verificação do projeto Maven `restaurante-soap` foi feita no Eclipse, com Java 17 e Apache Tomcat 10.1.61. O build Maven exibiu `BUILD SUCCESS` e o console do Tomcat identificou o conector HTTP `http-nio-8081`.

| Verificação                                          | Resultado observado                                                             |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- |
| Acesso a `localhost:8080`                            | O navegador retornou `ERR_CONNECTION_REFUSED`.                                  |
| Acesso a `localhost:8081/restaurante/soap/mesa?wsdl` | O Tomcat retornou HTTP 404, confirmando que o servidor respondia na porta 8081. |
| Acesso à mesma rota após informar as credenciais     | A resposta exibiu `404 Não Encontrado: Invalid Request`.                        |

Em uma das tentativas de iniciar a aplicação `/restaurante`, o Tomcat registrou `ClassNotFoundException` para `br.edu.soa.restaurante.aplicacao.Repositorio`. No **Deployment Assembly** do módulo `servidor`, o módulo `aplicacao` e as dependências Maven apareciam mapeados para `WEB-INF/lib`.

**Verificação concluída.** Após a autenticação, o Edge exibiu o XML de `MesaService` no endereço [http://localhost:8081/restaurante/soap/mesas?wsdl](http://localhost:8081/restaurante/soap/mesas?wsdl). O documento mostrou o namespace `http://restaurante.soa.edu.br/v2`, a importação do XSD por `?xsd=1` e as mensagens de `criarMesa`, `consultarMesa`, `listarMesas`, `atualizarMesa` e `excluirMesa`.


