# NEXA Social + NEXA PARTY Signaling Server 2.1.0

Servidor Node.js para contas, perfis, capas, amizades, presença, mensagens, grupos e sinalização WebSocket do NEXA PARTY.

## Deploy no Railway existente

Este pacote é para atualizar o serviço já conectado ao endereço `nexa-social-server-production.up.railway.app`.

1. Faça backup do repositório GitHub que está conectado ao serviço.
2. Abra esse repositório e coloque na raiz de deploy o conteúdo desta pasta: `package.json`, `server.js`, `smoke-test.js`, `README.md` e `.gitignore`.
3. Se o seu serviço Railway já usa uma pasta como Root Directory, mantenha os arquivos dentro dessa mesma pasta e não altere o Root Directory. O importante é que o `package.json` fique na raiz configurada para o serviço.
4. Confirme o Start Command `npm start` (pode deixar automático se Railway detectar o script no package.json).
5. Faça commit/push no GitHub. O Railway inicia um novo deploy se a integração automática estiver habilitada.
6. Preserve `NEXA_DATA_DIR=/data` e o Volume existente montado em `/data`. Não remova nem recrie o Volume.
7. Espere o deploy ficar `SUCCESS`, então abra `/health` no domínio público.

### Variáveis e armazenamento

- `NEXA_DATA_DIR=/data` deve continuar igual.
- `PORT` é fornecida pela plataforma. Não fixe uma porta manualmente.
- O processo escuta em `0.0.0.0` quando `PORT` está presente. Se houver `NEXA_HOST=127.0.0.1` definido nas variáveis, remova-o ou altere para `0.0.0.0`.
- Mantenha o domínio público existente para que as instalações atuais do NEXA continuem apontando para o mesmo endereço.

### Verificação

Abra:

`https://nexa-social-server-production.up.railway.app/health`

Esperado: JSON com `ok: true`, `service: "NEXA HUB Social"` e `version: "2.1.0"`.

O WebSocket de sinalização fica no mesmo domínio, caminho `/party`, usando WSS fornecido pelo domínio HTTPS. Não crie um segundo serviço nem abra uma porta separada para a sinalização.

### Teste local opcional

Na pasta deste servidor:

```bash
npm install
npm test
npm start
```

O teste automatizado cobre a API Social. Ele não substitui o teste real de WebRTC com câmeras, microfones e redes diferentes.

## Importante

O servidor não retransmite áudio/vídeo. Ele autentica os usuários e troca mensagens de sinalização para os navegadores Electron formarem conexões WebRTC P2P. Não há TURN neste pacote. O tráfego e o custo do Railway não são necessariamente zero, mesmo com mídia P2P, e as redes de alguns participantes podem bloquear conexões diretas.
