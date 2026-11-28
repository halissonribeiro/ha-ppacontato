# Integração PPA Contatto para Home Assistant

Controle seus portões e relés PPA Contatto direto pelo Home Assistant.

Versão melhorada por [@halissonribeiro](https://github.com/halissonribeiro), baseada no projeto original de
**Tarik Caramanico** ([tarikbc/ha-ppa-contatto](https://github.com/tarikbc/ha-ppa-contatto)).

## Funcionalidades

🚪 **Portão** - abrir e fechar separados e seguros, com o estado real do portão
🔌 **Porta** - controle pelo relé, com duração configurável
🟢 **Online/offline** - sensor de conectividade em tempo real
📊 **Status em tempo real** - atualizações instantâneas via WebSocket
👤 **Atividade** - veja quem fez cada ação e quando
🛠️ **Diagnóstico** - versão do firmware e modelo do controlador
⚙️ **Configuração** - nomes, notificações, visibilidade e duração do relé

## Requisitos

- Conta PPA Contatto (e-mail e senha)
- Dispositivo PPA Contatto compatível
- Home Assistant 2023.4.0 ou mais novo

## Configuração rápida

1. Instale pelo HACS (repositório personalizado) ou manualmente
2. Reinicie o Home Assistant
3. Adicione a integração "PPA Contatto" em **Configurações** → **Dispositivos e serviços**
4. Informe seu e-mail e senha

Esta integração não é oficial nem tem suporte da PPA.
