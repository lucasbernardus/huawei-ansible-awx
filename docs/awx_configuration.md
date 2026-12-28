# Configuração no AWX / AWX Configuration

## Objetos recomendados

1. **Project:** apontar para este repositório Git.
2. **Inventory:** criar um inventário dedicado aos equipamentos de laboratório.
3. **Credential:** criar credencial de máquina/rede conforme o método de autenticação SSH utilizado.
4. **Execution Environment:** utilizar uma imagem que contenha Ansible Core e as collections de `requirements.yml`.
5. **Job Template:** selecionar projeto, inventário, credencial, Execution Environment e um playbook.

## Variáveis e segredos

As variáveis não sensíveis de conexão estão em `group_vars/huawei_vrp.yml`. Configure usuário, senha ou chave SSH na credencial do AWX. Não coloque segredos no inventário, no Git ou em variáveis versionadas.

## Primeira execução

Comece com `playbooks/collect_version.yml` em um único equipamento de laboratório. Depois valide `collect_interfaces.yml`. Execute o backup somente após confirmar o diretório de saída e as permissões do Execution Environment.

No AWX, arquivos gravados no executor podem não ficar disponíveis após o job. Para retenção de backups, configure um fluxo de artefatos/armazenamento apropriado e valide como o ambiente AWX disponibiliza esses arquivos.
