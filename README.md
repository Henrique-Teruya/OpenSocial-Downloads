# OpenSocial Desktop

Instale o estúdio para organizar vídeos, preparar legendas com sua IA, manter um calendário e acompanhar as publicações. A mesma instalação atende a interface, o comando `opensocial` e clientes MCP. O desktop e o servidor próprio usam a licença AGPL-3.0 e funcionam sem assinatura do OpenSocial.

## Instalar no computador

A pré-release 0.1.1 tem instaladores para macOS Apple Silicon e Intel, Windows x64 e Debian/Ubuntu x86-64. Baixe o arquivo da sua plataforma e compare o SHA-256 com a linha correspondente em `SHA256SUMS.txt`. Os pacotes macOS são de teste, sem assinatura Developer ID nem notarização. O executável Windows foi validado no Windows Server 2022, sem assinatura Authenticode. A validação em PCs físicos com Windows 10 e 11 está pendente. [Instaladores, fonte e hashes](https://github.com/Henrique-Teruya/OpenSocial-Downloads/releases/tag/v0.1.1-test.1)

1. Abra o `.pkg` da arquitetura do seu Mac ou execute o instalador `.exe` no Windows. No Debian ou Ubuntu, rode `sudo apt install ./OpenSocial-0.1.1-linux-amd64.deb` na pasta do download.
2. Abra o OpenSocial ou use a CLI em um novo terminal. Uma instalação nova cria o estúdio pessoal para o usuário do computador, sem cadastro. Se estiver atualizando um desktop com uma conta existente, abra o aplicativo e confirme uma vez a conta que deseja vincular.
3. Confira o acesso local e, se usar o Codex, registre o MCP e abra uma nova sessão do cliente.

```sh
opensocial doctor --json
opensocial accounts list --json
opensocial skills list
opensocial agents setup codex
```

O instalador inclui oito skills de TikTok para legenda, hashtags, gancho, audiência e planejamento, entre outros recursos. Claude Code e Antigravity têm os comandos `opensocial agents setup claude` e `opensocial agents setup antigravity`. Para upload pelo MCP, configure `OPENSOCIAL_MEDIA_ROOT` com a pasta de vídeos autorizada no ambiente do conector. O agente pode consultar `agents_connection` para conferir o workspace e as permissões. O serviço local precisa estar ativo e a máquina acordada no horário do envio.

## Obter o código desta release

Baixe `OpenSocial-0.1.1-source.tar.gz` e `SHA256SUMS.txt` da mesma versão em uma pasta vazia. No macOS ou Linux, valide o arquivo antes de extrair.

```sh
arquivo=OpenSocial-0.1.1-source.tar.gz
awk -v f="$arquivo" '$2 == f' SHA256SUMS.txt | shasum -a 256 -c - &&
  tar -xzf "$arquivo" && cd OpenSocial-0.1.1
```

No Linux com GNU coreutils, use `sha256sum -c -` no lugar de `shasum -a 256 -c -`. O manual offline está em `apps/site/manual/`. O arquivo-fonte inclui os guias em `docs/`, os testes em `tests/` e os arquivos do Docker Compose.

### Executar pelo fonte sem Docker

Instale Node.js 24 com npm, FFmpeg e FFprobe disponíveis no PATH. Na pasta extraída, instale as dependências e inicie o estúdio.

```sh
npm ci
ENABLE_SIMULATED=true npm run dev
```

Abra `http://localhost:3000/estudio` e entre com sua conta dessa instalação ou crie uma no primeiro acesso. O processo inicia a interface, a API com a fila local e a ponte de IA. O banco integrado e os arquivos ficam em `.data/`. Em outro terminal, dentro da mesma pasta, use o CLI da cópia local.

```sh
npm run cli -- login --url http://localhost:3000
npm run cli -- accounts list --json
OPENSOCIAL_CLI_PATH="$PWD/scripts/opensocial.mjs" npm run cli -- agents setup codex
```

No Linux, o CLI usa o Secret Service e `secret-tool` para guardar a delegação. Para fazer backup da instalação local pelo fonte, pare o serviço e copie `.data/` e a configuração privada que contém `APP_SECRET`, caso tenha definido essa variável.

### Hospedar no próprio servidor

Use Docker Engine com Compose v2, Node.js 24 com npm para o setup e um host que permaneça ligado. Na raiz extraída, execute `npm run setup` para gerar `.env` e as chaves da instalação.

Para experimentar em loopback, mantenha `PUBLIC_URL=http://localhost:3000`, rode `docker compose up -d --build` e abra `http://localhost:3000/estudio` no host.

Para HTTPS, aponte o DNS do domínio para o servidor e disponibilize as portas 80 e 443 para o Caddy. No `.env`, ajuste os três valores abaixo, preservando os segredos gerados pelo setup.

```dotenv
STUDIO_HOST=social.exemplo.com
PUBLIC_URL=https://social.exemplo.com
BILLING_MODE=local
```

Substitua o domínio e inicie os serviços com as configurações validadas.

```sh
docker compose -f compose.yaml -f compose.hosted.yaml config -q
docker compose -f compose.yaml -f compose.hosted.yaml up -d --build
docker compose -f compose.yaml -f compose.hosted.yaml ps
curl -fsS https://social.exemplo.com/health
```

Crie a conta em `https://social.exemplo.com/estudio`. No computador do criador, escolha o mesmo servidor na interface e no CLI.

```sh
opensocial profile use https://social.exemplo.com
opensocial login
opensocial delivery health --json
```

O servidor mantém a mídia e a fila mesmo depois que o cliente se desconecta. Para investigar falhas, execute `docker compose -f compose.yaml -f compose.hosted.yaml logs --tail=80 api worker`. Antes de atualizar, pare as gravações e faça uma cópia consistente do PostgreSQL, dos objetos de mídia e do `.env`, inclusive `APP_SECRET`. Para restaurar, use volumes separados e a mesma chave. Confira saúde, mídia e trabalhos pendentes antes de reativar o worker. Para atualizar no mesmo host, preserve volumes, configuração e nome do projeto Compose e repita `up -d --build` com os arquivos da nova versão.

## Autorizar as redes e a IA

Em **Contas**, cada criador autoriza sua conta no navegador do provedor. Em uma instalação com **conexão gerenciada** liberada para aquela rede, o aplicativo de desenvolvedor pertence ao operador do OpenSocial. A opção depende da aprovação e da configuração por rede. Instalações independentes também aceitam **credenciais próprias** em Configurações. O administrador cadastra o aplicativo uma vez e os criadores autorizam suas contas.

| Rede | Credenciais próprias do operador |
| --- | --- |
| YouTube | Habilite Data API v3 e YouTube Analytics API. Cadastre o retorno `PUBLIC_URL/api/social/youtube/callback` no cliente OAuth web. |
| Instagram | Use conta profissional e configure o app Meta, o ID da configuração para Login Unificado e o retorno HTTPS `PUBLIC_URL/api/social/instagram/callback`. Publicar Reels e consultar insights exigem permissões específicas. |
| TikTok | Login Kit usa o retorno HTTPS `PUBLIC_URL/api/social/tiktok/callback`. Direct Post usa `video.publish` e exige revisão do criador por vídeo. Publicação pública depende da auditoria do app. Leitura de vídeos públicos e seguidores usa `video.list` e `user.info.stats`, respectivamente. |

Substitua `PUBLIC_URL` pela origem real do servidor. Para Instagram e TikTok locais com credenciais próprias, registre o callback HTTPS compatível exibido pelo estúdio. Confira as variáveis de cada integração em `.env.example`. A simulação permite experimentar o estúdio enquanto o acesso a uma rede está pendente.

O chat integrado requer consentimento do usuário para o provedor de IA em **Configurações → Inteligências artificiais**. O agente externo usa sua própria autenticação e uma delegação OpenSocial. Antes de confirmar, confira vídeo, conta, legenda, fuso e horário. O manual também pode ser consultado pelo CLI com `opensocial docs read agents`. [Manual do estúdio](https://opensocial-two.vercel.app/docs/pt-BR/index.html)
