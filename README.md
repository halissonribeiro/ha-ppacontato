# Integração PPA Contatto para Home Assistant

> **Versão melhorada por [@halissonribeiro](https://github.com/halissonribeiro)**
>
> Este repositório é um fork de [tarikbc/ha-ppa-contatto](https://github.com/tarikbc/ha-ppa-contatto),
> criado por **Tarik Caramanico** ([@tarikbc](https://github.com/tarikbc)). Todo o crédito pela engenharia
> reversa original e pela implementação base é dele. O histórico git original foi preservado e o código
> continua sob a [LICENÇA](LICENSE) original (MIT + restrição de uso), cujo aviso de copyright deve ser mantido.
>
> As melhorias deste fork foram feitas por **Halisson Ribeiro** ([@halissonribeiro](https://github.com/halissonribeiro)).
> Veja a seção [O que este fork adiciona](#o-que-este-fork-adiciona).

[![GitHub Release][releases-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![Mantenedor][maintenance-shield]][user_profile]

<img src="https://brands.home-assistant.io/ppa_contatto/icon.png" alt="PPA Contatto" width="200" align="right">

Integração personalizada do Home Assistant para portões e relés (controladores de acesso) **PPA Contatto**.

## O que este fork adiciona

Melhorias feitas por [@halissonribeiro](https://github.com/halissonribeiro) em relação ao projeto original:

- **Sensor online/offline**: novo `binary_sensor` de conectividade, atualizado em tempo real pelos eventos
  `device/connected` e `device/disconnected` do WebSocket. Quando o dispositivo cai, os covers de portão e porta
  também ficam indisponíveis, em vez de mostrar um estado antigo.
- **Estado real do portão**: a posição vem do status ao vivo do dispositivo (REST `/devices` + eventos
  `device/status`), a mesma fonte usada pelo app Contatto. O histórico de relatórios fica só como reserva.
- **Abrir e fechar separados e seguros**: o hardware PPA tem um único comando de "pulso" (toggle). A integração só
  envia o pulso quando a posição atual é diferente da pedida. Assim, `abrir` num portão já aberto não faz nada
  (nunca fecha quando você pediu para abrir). Se a posição for desconhecida, o comando é recusado em vez de adivinhar.
- **Sensores de diagnóstico**: versão do firmware e modelo do controlador.

## Funcionalidades

- **Autenticação**: login com e-mail e senha, com renovação automática do token
- **Atualizações em tempo real**: conexão WebSocket para mudanças instantâneas de portão/relé (sem atraso de polling)
- **Gerenciamento de token**: renovação automática do JWT, inclusive tratando erro 500 de token expirado
- **Descoberta de dispositivos**: encontra automaticamente todos os portões e relés da sua conta
- **Controle por cover**: abra e feche portões e portas pelas entidades `cover` do Home Assistant
- **Conectividade**: sensor online/offline por dispositivo
- **Histórico de atividade**: veja quem fez cada ação e quando
- **Informações do dispositivo**: número de série, firmware, modelo, endereço MAC
- **Configuração do dispositivo**: nomes, notificações, visibilidade e comportamento do relé
- **Duração do relé**: modo pulso (botão momentâneo) ou modo liga/desliga

## Instalação

> **Importante**: este fork usa o mesmo domínio (`ppa_contatto`) da integração original. Se você já tem a versão
> do Tarik instalada, remova-a antes de instalar esta.

### Via HACS (repositório personalizado)

1. Tenha o [HACS](https://hacs.xyz/) instalado
2. No HACS, abra o menu (⋮) → **Repositórios personalizados**
3. Adicione `https://github.com/halissonribeiro/ha-ppacontato` com a categoria **Integração**
4. Procure por "PPA Contatto" e instale
5. Reinicie o Home Assistant
6. Vá em **Configurações** → **Dispositivos e serviços** → **Adicionar integração**
7. Procure por "PPA Contatto" e informe suas credenciais

### Instalação manual

1. Baixe este repositório (botão **Code** → **Download ZIP**) ou a última release, se houver
2. Copie a pasta `custom_components/ppa_contatto` para o diretório `custom_components` do seu Home Assistant
   - O caminho deve ficar assim: `config/custom_components/ppa_contatto/`
3. Reinicie o Home Assistant
4. Vá em **Configurações** → **Dispositivos e serviços** → **Adicionar integração**
5. Procure por "PPA Contatto" e informe o e-mail e a senha da sua conta PPA Contatto

## Configuração

A configuração é feita apenas pela interface (não há suporte a YAML). Ao adicionar a integração, informe:

- **E-mail**: o e-mail da sua conta PPA Contatto
- **Senha**: a senha da sua conta PPA Contatto

## Uso

> **Observação**: troque `abc12345` pelo número de série do seu dispositivo. A integração descobre os dispositivos
> pela API e cria as entidades usando o número de série.

### Covers (controle principal)

A integração cria uma entidade `cover` para cada portão e porta marcados como visíveis na sua conta:

- **Portão** (`cover.abc12345_gate`): abre e fecha o portão. Portões podem ficar abertos por bastante tempo.
  - **Abrir e fechar separados**: o comando só é enviado quando a posição conhecida é diferente da pedida.
    `cover.open_cover` num portão aberto (ou `cover.close_cover` num portão fechado) não faz nada. Com a posição
    desconhecida, o comando é recusado.
  - **Origem da posição**: status ao vivo do dispositivo (REST `/devices` + eventos `device/status`), igual ao app.
- **Porta** (`cover.abc12345_door`): controla a porta pelo relé. O comportamento depende da duração do relé:
  - **Modo pulso** (duração positiva): funciona como um botão e mostra "abrindo" durante o acionamento
  - **Modo liga/desliga** (duração `-1`): a porta fica aberta ou fechada até o próximo acionamento

### Conectividade (binary sensor)

- **Online** (`binary_sensor.abc12345_online`, diagnóstico): indica se o controlador está conectado à nuvem PPA
  - Atualizado em tempo real pelos eventos `device/connected` e `device/disconnected` do WebSocket
  - Os covers de portão e porta ficam indisponíveis assim que o dispositivo fica offline

### Sensores

- **Última ação** (`sensor.abc12345_last_action`): data e hora da atividade mais recente
- **Último usuário** (`sensor.abc12345_last_user`): nome de quem fez a última ação
- **Status do portão** (`sensor.abc12345_gate_status`): status atual do portão, com histórico
- **Status do relé** (`sensor.abc12345_relay_status`): status atual do relé, com histórico

### Sensores de diagnóstico

- **Firmware** (`sensor.abc12345_firmware`): versão do firmware do controlador
- **Modelo** (`sensor.abc12345_model`): modelo de hardware do controlador

### Switches de configuração

- **Favorito** (`switch.abc12345_favorite`): marca ou desmarca o dispositivo como favorito
- **Notificações** (`switch.abc12345_notifications`): ativa ou desativa notificações
- **Visibilidade** (`switch.abc12345_gate_visible`, `switch.abc12345_relay_visible`): mostra ou oculta portão e relé

### Entidades numéricas

- **Duração do relé** (`number.abc12345_relay_duration`), em milissegundos:
  - `-1` para modo liga/desliga (o relé fica ligado até ser desligado)
  - Qualquer valor positivo (ex.: `1000`) para modo pulso, com essa duração
  - Faixa: -1 a 30000 ms (máximo de 30 segundos). Padrão: 1000 ms (pulso de 1 segundo)

### Entidades de texto

- Nomes personalizados para o portão e o relé

### Atributos das entidades

- **Básico**: ID do dispositivo, endereço MAC, versão do firmware, papel do usuário
- **Status**: status atual e último status dos relatórios
- **Atividade**: horário e usuário da última ação

### Exemplos de automação

```yaml
# Abrir o portão ao chegar em casa
automation:
  - alias: "Abrir portão na chegada"
    trigger:
      - platform: zone
        entity_id: person.joao
        zone: zone.home
        event: enter
    action:
      - service: cover.open_cover
        target:
          entity_id: cover.abc12345_gate

# Avisar quando alguém usar o portão
automation:
  - alias: "Notificação de atividade no portão"
    trigger:
      - platform: state
        entity_id: sensor.abc12345_last_user
    action:
      - service: notify.mobile_app_celular_do_joao
        data:
          message: >
            Atividade no portão!
            {{ states('sensor.abc12345_last_user') }}
            fez uma ação às
            {{ states('sensor.abc12345_last_action') }}

# Avisar quando o controlador ficar offline
automation:
  - alias: "Portão offline"
    trigger:
      - platform: state
        entity_id: binary_sensor.abc12345_online
        to: "off"
        for: "00:05:00"
    action:
      - service: notify.mobile_app_celular_do_joao
        data:
          message: "O controlador do portão está offline há 5 minutos."
```

## Endpoints da API

A integração usa os seguintes endpoints da PPA Contatto:

- **Autenticação**: `https://auth.ppacontatto.com.br/login/password`
- **Renovação de token**: `https://auth.ppacontatto.com.br/token/renew`
- **Lista de dispositivos**: `https://api.ppacontatto.com.br/devices`
- **Controle do dispositivo**: `https://api.ppacontatto.com.br/device/hardware/{serial}`
- **Relatórios do dispositivo**: `https://api.ppacontatto.com.br/device/{serial}/reports`
- **Tempo real**: `wss://realtime.ppacontatto.com.br/socket.io/` (WebSocket)

> O controlador é um ESP32 que só mantém conexão de saída com a nuvem PPA. Não existe controle local pela rede:
> sem internet, nem o Home Assistant nem o app conseguem acionar o portão.

## Detalhes do protocolo WebSocket

A integração usa o protocolo Socket.IO v4 para comunicação em tempo real:

- **URL de conexão**: `wss://realtime.ppacontatto.com.br/socket.io/?auth=Bearer%20TOKEN`
- **Transporte**: conexão WebSocket direta, com interpretação manual do protocolo Socket.IO
- **Eventos**: `device/status` (estado do portão/relé), `device/connected` e `device/disconnected`
  (dispositivo online/offline, payload `{"serial": "ABC12345"}`)
- **Formato dos dados** (`device/status`):
  ```json
  {
    "serial": "ABC12345",
    "status": {
      "gate": "closed", // ou "open"
      "relay": "off" // ou "on"
    }
  }
  ```
- **Ping**: a cada 25 segundos, com timeout de 20 segundos
- **Handshake**: após a conexão inicial ("0"), envia o pedido de namespace ("40")
- **Keep-alive**: envia pong ("3") após cada mensagem, depois que o namespace conecta
- **Reconexão**:
  - **Tentativas iniciais**: 5 tentativas com 5 segundos de intervalo
  - **Backoff exponencial**: depois de 5 falhas, o intervalo cresce (5s → 10s → 20s → 40s → máximo de 5 min)
  - **Nunca desiste**: continua tentando indefinidamente
  - **Reset do contador**: zera após 5 minutos de conexão estável

## Solução de problemas

### Autenticação

- **Credenciais inválidas**: confira o e-mail e a senha
- **Token expirado**: a integração renova o token sozinha, não é preciso fazer nada
- **Rede**: o Home Assistant precisa alcançar os servidores da PPA (API e WebSocket)
- **Conta**: verifique se a conta está ativa e tem acesso ao dispositivo

### Dispositivo não aparece

- Confira se o dispositivo está marcado como visível no app PPA Contatto
- Verifique se o dispositivo está online e autorizado
- Recarregue a integração se o dispositivo foi adicionado recentemente

### Portão não obedece

- Verifique o sensor **Online**: se estiver offline, o comando não chega ao portão
- Se a posição do portão estiver desconhecida, o comando é recusado de propósito (veja os logs)
- Confira se sua conta tem permissão de controle no dispositivo

### Logs

Para ativar logs detalhados:

```yaml
logger:
  default: warning
  logs:
    custom_components.ppa_contatto: debug
```

## Desenvolvimento

### Requisitos

- Python 3.9+
- Home Assistant 2023.4+

### Ambiente

```bash
git clone https://github.com/halissonribeiro/ha-ppacontato.git
cd ha-ppacontato
```

Copie `custom_components/ppa_contatto` para o `custom_components` do seu Home Assistant e reinicie.

### Testes manuais da API

```bash
# Autenticação
curl -X POST 'https://auth.ppacontatto.com.br/login/password' \
  -H 'Content-Type: application/json' \
  -d '{"email":"seu-email@exemplo.com","password":"sua-senha"}'

# Renovação de token (troque SEU_REFRESH_TOKEN)
curl -X POST 'https://auth.ppacontatto.com.br/token/renew' \
  -H 'Content-Type: application/json' \
  -d '{"refreshToken":"SEU_REFRESH_TOKEN"}'

# Lista de dispositivos (troque SEU_TOKEN)
curl 'https://api.ppacontatto.com.br/devices' \
  -H 'Authorization: Bearer SEU_TOKEN'

# Relatórios do dispositivo (troque SEU_TOKEN e SERIAL)
curl 'https://api.ppacontatto.com.br/device/SERIAL/reports?page=0&total=10' \
  -H 'Authorization: Bearer SEU_TOKEN'
```

### Gerando releases

```bash
# Gerador interativo de release
./release.sh

# Ou direto pelo Python
python3 build_release.py
```

O script mostra a versão atual, atualiza o `manifest.json`, cria commit e tag e publica a release no GitHub.

> **Observação**: o `hacs.json` não usa `zip_release`. O HACS baixa a pasta `custom_components/ppa_contatto`
> direto da última release (ou do branch `main`, se não houver release). Por isso a instalação funciona mesmo
> sem nenhuma release publicada.

## Contribuindo

1. Faça um **fork** do repositório
2. **Crie** uma branch (`git checkout -b feature/minha-melhoria`)
3. **Faça commit** das mudanças (`git commit -m 'Adiciona minha melhoria'`)
4. **Envie** a branch (`git push origin feature/minha-melhoria`)
5. **Abra** um Pull Request

Bugs e sugestões deste fork: [Issues](https://github.com/halissonribeiro/ha-ppacontato/issues).

## Créditos

- **Tarik Caramanico** ([@tarikbc](https://github.com/tarikbc)): autor original da integração e da engenharia
  reversa da API PPA Contatto ([projeto original](https://github.com/tarikbc/ha-ppa-contatto)).
- **Halisson Ribeiro** ([@halissonribeiro](https://github.com/halissonribeiro)): melhorias deste fork
  (sensor online/offline, estado real do portão, abrir/fechar seguros, sensores de firmware e modelo).

## Licença

Este projeto está sob a licença MIT com restrição de uso definida pelo autor original. Veja o arquivo
[LICENSE](LICENSE) para os detalhes.

## Aviso

Esta integração não é oficial nem tem suporte da PPA. Use por sua conta e risco.

---

[commits-shield]: https://img.shields.io/github/commit-activity/y/halissonribeiro/ha-ppacontato.svg?style=for-the-badge
[commits]: https://github.com/halissonribeiro/ha-ppacontato/commits/main
[maintenance-shield]: https://img.shields.io/badge/mantenedor-Halisson%20Ribeiro%20%40halissonribeiro-blue.svg?style=for-the-badge
[releases-shield]: https://img.shields.io/github/release/halissonribeiro/ha-ppacontato.svg?style=for-the-badge
[releases]: https://github.com/halissonribeiro/ha-ppacontato/releases
[user_profile]: https://github.com/halissonribeiro
