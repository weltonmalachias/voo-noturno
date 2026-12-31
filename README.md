# Voo Noturno

Jogo web instalável (PWA), sem dependências de build.

## Testar localmente

Sirva os arquivos por HTTP local (service workers não funcionam ao abrir o HTML como `file://`):

```sh
python3 -m http.server 4173
```

Abra `http://localhost:4173` em um navegador compatível. Em Android, use Chrome e escolha **Instalar app** no menu do navegador ou no botão do jogo quando ele aparecer. O jogo também pode ser carregado uma vez e usado offline.

## Site público

O GitHub Actions publica automaticamente cada alteração em `main` pelo GitHub Pages:

**https://weltonmalachias.github.io/voo-noturno/**

O primeiro deploy pode levar alguns minutos. O GitHub fornece HTTPS para esse endereço sem configuração de DNS.

## Preparar para a Play Store

A Play Store não publica um site/PWA diretamente. É preciso empacotar o site HTTPS como Android App Bundle (AAB), por exemplo usando uma Trusted Web Activity com Bubblewrap:

1. Aguarde o primeiro deploy e confirme que `https://weltonmalachias.github.io/voo-noturno/manifest.webmanifest` está acessível.
2. Em uma máquina com Java, Android SDK e Bubblewrap, execute `bubblewrap init --manifest https://weltonmalachias.github.io/voo-noturno/manifest.webmanifest`.
3. Use o identificador `io.github.weltonmalachias.voonoturno` e gere o AAB assinado com `bubblewrap build`.
4. Para a experiência Trusted Web Activity sem a barra do navegador, publique o Digital Asset Links em `https://weltonmalachias.github.io/.well-known/assetlinks.json`, no domínio raiz, com o identificador e a impressão digital SHA-256 do certificado de assinatura.
5. Teste o AAB e envie-o pelo Google Play Console, atendendo aos requisitos atuais de conta, conteúdo e política da Play Store.

A chave privada de assinatura deve ser criada e guardada pelo responsável pela publicação; nunca a envie ao repositório. O ambiente de desenvolvimento atual não tem Android SDK nem Bubblewrap, então o AAB ainda precisa ser gerado em uma máquina configurada para Android.
