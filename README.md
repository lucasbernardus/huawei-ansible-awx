# Huawei Network Automation with Ansible & AWX

**Documentação bilíngue | Português / English**

Projeto de portfólio para demonstrar automação e coleta de informações em equipamentos Huawei usados em ambientes de provedores e redes corporativas, utilizando Ansible, Ansible Navigator/Execution Environments e AWX.

> **Status:** estrutura inicial. Os playbooks deste primeiro estágio são destinados a equipamentos Huawei com CLI VRP compatível. A compatibilidade deve ser validada por modelo e versão antes do uso em produção. O Huawei MA5800 será tratado em uma etapa específica, pois sua CLI de OLT não deve ser presumida idêntica à CLI VRP de switches e roteadores.

## Objetivos

- Padronizar inventário e variáveis de conexão.
- Coletar versão e informações básicas dos equipamentos.
- Coletar resumo de interfaces.
- Fazer backup da configuração em arquivo no ambiente executor.
- Integrar os playbooks a projetos, inventários e credenciais do AWX.
- Documentar testes e compatibilidade por família/modelo.

## Estrutura

```text
huawei-ansible-awx/
├── README.md
├── requirements.yml
├── inventory/
│   └── hosts.yml
├── group_vars/
│   └── huawei_vrp.yml
├── playbooks/
│   ├── collect_version.yml
│   ├── collect_interfaces.yml
│   └── backup_config.yml
└── docs/
    ├── installation.md
    ├── awx_configuration.md
    └── supported_devices.md
```

## Plataformas inicialmente consideradas

- Switches Huawei S5720, S6720, S6730 e S6780.
- Roteadores Huawei NE8000.
- OLT Huawei MA5800: validação e automação em trilha separada.

A lista indica o escopo pretendido, não uma certificação de compatibilidade. Registre no documento de testes o modelo exato, versão de software, comando validado e resultado.

## Requisitos

- AWX ou Ansible executado em um ambiente Linux.
- Execution Environment com Python, Ansible Core e as collections declaradas em `requirements.yml`.
- Acesso SSH aos equipamentos.
- Usuário com permissões de leitura para os comandos de diagnóstico e, quando necessário, permissões apropriadas para operações de configuração.
- Credenciais armazenadas no AWX Credential Store ou em mecanismo seguro equivalente.

## Preparação

Instale as collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

Ajuste o inventário de exemplo e configure as credenciais no AWX. Nunca grave senhas, chaves privadas, IPs de produção ou configurações reais neste repositório público.

## Playbooks iniciais

| Playbook | Finalidade |
|---|---|
| `collect_version.yml` | Executar `display version` |
| `collect_interfaces.yml` | Executar `display interface brief` |
| `backup_config.yml` | Coletar `display current-configuration` e salvar o resultado no executor |

Os comandos podem variar conforme família, versão e modo de operação do equipamento. Faça primeiro testes em laboratório e em modo somente leitura.

## Segurança

- Use credenciais do AWX, nunca variáveis com senhas commitadas.
- Utilize contas individuais e privilégio mínimo.
- Restrinja acesso SSH dos executores aos endereços necessários.
- Revise e anonimize saídas antes de publicá-las.
- Não publique dados de clientes, endereços, topologias ou configurações de produção.

## English

This repository is a practical portfolio project for Huawei network automation using Ansible and AWX. The initial examples target Huawei devices with a compatible VRP CLI. Device and software-version compatibility must be tested before production use. The MA5800 OLT will have a separate validation track.

The examples are intended for controlled lab environments and read-only discovery. Store secrets in AWX credentials or another secure secret manager. Never commit production credentials, customer data, live configurations, or sensitive network details.

## Roadmap

- [x] Initial repository structure and documentation.
- [ ] Validate SSH and Ansible connectivity with a lab device.
- [ ] Validate version and interface collection.
- [ ] Validate configuration backup and artifact retention.
- [ ] Build and document a reproducible AWX Execution Environment.
- [ ] Add model-specific support notes and MA5800-specific workflows.
- [ ] Add safe configuration tasks with explicit review and approval.

---
Maintained as a technical learning and portfolio project.
