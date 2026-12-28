# Matriz de compatibilidade / Supported devices

Esta matriz é um registro de validação. A inclusão de um modelo abaixo indica que ele está no escopo de testes, não que todos os playbooks já foram comprovados nele.

| Família / modelo | Plataforma/CLI esperada | Situação |
|---|---|---|
| Huawei S5720 | VRP | A validar |
| Huawei S6720 | VRP | A validar |
| Huawei S6730 | VRP | A validar |
| Huawei S6780 | VRP | A validar |
| Huawei NE8000 | VRP | A validar |
| Huawei MA5800 | CLI de OLT | Trilha separada; não presumir compatibilidade com módulos CE |

## Registro de teste

Para cada equipamento, documente:

- Modelo e versão de software.
- Versão do Ansible Core e das collections.
- Método de conexão e autenticação (sem registrar segredos).
- Comando executado.
- Resultado: sucesso, falha ou parcialmente validado.
- Observações e limitações.

## Importante

A collection `community.network` é legada/depreciada. O uso inicial neste projeto é uma linha de base de laboratório, não uma declaração de suporte oficial atual. A compatibilidade precisa ser confirmada no equipamento e na versão exatos.
