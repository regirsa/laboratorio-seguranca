# Laboratório de segurança — Canarytoken HTTP

Este laboratório demonstra um alerta de acesso a uma URL de teste criada
pelo próprio participante no serviço Thinkst Canarytokens.
## Resultado do teste

> [!NOTE]
> **Alerta recebido com sucesso.** Abri o link de teste no celular
> e confirmei que o aviso do Canarytoken chegou por e-mail.

## Como reproduzir

1. Abra [Canarytokens](https://canarytokens.org/generate) e selecione **Web bug**
   (Canarytoken HTTP).
2. Informe um e-mail seu para receber o alerta e escreva uma descrição, como
   `Laboratório HTTP — teste manual`. Gere o token.
3. Guarde a URL gerada em `canarytoken.local.txt`, um arquivo local ignorado
   pelo Git. Abra a URL manualmente no navegador uma vez.
4. Confirme a chegada do alerta no e-mail e compare o horário com o do teste.
   Se quiser publicar o resultado, registre o que observou e o tempo aproximado
   até o alerta, sem incluir a URL ativa, seu e-mail ou o endereço IP.

O teste é considerado concluído quando o alerta chega com a descrição esperada.
Um alerta registra que a URL recebeu uma requisição. Pré-visualizadores de
links e scanners também podem acessá-la.

[Documentação do Canarytoken HTTP](https://docs.canarytokens.org/guide/http-token)
