# Instalação / Installation

## Pré-requisitos

- Ansible Core compatível com as collections do projeto.
- Python disponível no Execution Environment.
- Acesso SSH ao equipamento de laboratório.
- Usuário de rede com permissão de leitura.

## Instalar collections

Na máquina de desenvolvimento ou durante a construção do Execution Environment:

```bash
ansible-galaxy collection install -r requirements.yml
ansible-galaxy collection list
ansible --version
```

## Teste de sintaxe

```bash
ansible-playbook -i inventory/hosts.yml playbooks/collect_version.yml --syntax-check
ansible-playbook -i inventory/hosts.yml playbooks/collect_interfaces.yml --syntax-check
ansible-playbook -i inventory/hosts.yml playbooks/backup_config.yml --syntax-check
```

## Observações

Os módulos `community.network.ce_*` pertencem a uma collection legada/depreciada. Este repositório começa com as versões já avaliadas no ambiente de laboratório, mas isso não representa recomendação de longo prazo nem garantia de suporte a todos os modelos. A evolução para uma abordagem mantida será avaliada após confirmar os modelos e versões disponíveis.

Nunca execute tarefas de alteração de configuração sem revisão, janela de manutenção, backup e plano de rollback.
