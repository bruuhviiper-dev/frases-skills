---
name: padronizacao-master
description: >-
  Playbook de padronização "master" dos apps de frases (Flutter, template
  frases_status) da Phantom Tecnologia para a Play Store. Invoque quando o
  usuário disser "padronize o appN", "deixa o appN igual aos outros",
  "padroniza como os outros" ou equivalente. Levanta os requisitos e executa
  os 9 blocos até a entrega (AAB + screenshots + capa + ícone + ASO + nota).
---

# Padronização Master — apps de frases (Phantom Tecnologia)

> ⚠️ **PARCIALMENTE DESATUALIZADA (2026-10) — prefira a skill `padronizacao-app2`.**
> Em especial, o **bloco 5 (notificação clicável com `payload:body` + `BigTextStyle`)
> está OBSOLETO**: o padrão atual é notificação **GENÉRICA** (`payload` nulo, sem
> `BigTextStyle`). Caminhos aqui também são antigos (`Desktop\appN`,
> `entregaveis_playstore`) — hoje é `Desktop\Apps Phantom\appN - Nome` e
> `_Entregaveis\`. Use este arquivo só pelos blocos ainda válidos (R8/proguard,
> splash v31, capa, screenshots, ASO no apêndice). Padrão corrente = `padronizacao-app2`.

Quando o usuário pedir para padronizar um app (ex.: "padronize o app8 como os
outros"), siga ESTE playbook. Não peça para o usuário recompactar nada — tudo
está aqui. Trabalhe **parte por parte**, commitando/enviando a cada bloco.

## 0) Localizar o projeto e levantar requisitos (rodar SEMPRE primeiro)

- Pasta canônica: `C:\Users\Particular\Desktop\appN`. Se NÃO existir, clonar de
  `github.com/bruuhviiper-dev/appN` (com token, depois limpar o token do remote:
  `git remote set-url origin https://github.com/bruuhviiper-dev/appN.git`).
- Rodar o levantamento (bash, cada linha com echo próprio — NÃO encadear com `&&`
  que quebra no primeiro grep sem match):
  - `grep` developer/appName/packageId em `lib/data/app_info.dart`
  - R8: `isMinifyEnabled|isShrinkResources|ndkVersion` em `android/app/build.gradle.kts`; existe `proguard-rules.pro`?
  - Ads: `_useTestAds` + `_real*` em `lib/services/ads_service.dart`; `APPLICATION_ID` no manifesto (é teste `3940256099942544` ou real `5880219350817278`?)
  - Manifesto reboot-safe: `POST_NOTIFICATIONS|RECEIVE_BOOT_COMPLETED|VIBRATE|ScheduledNotificationBootReceiver`
  - Banner: `AdSize.banner` (fixo) vs `getAnchoredAdaptiveBannerAdSize`
  - Splash/notif: existem `lib/screens/splash_screen.dart` e `message_notification_screen.dart`? `main.dart` tem `_RootGate`/`onSelectMessage`?
  - Conteúdo: categorias em `lib/data/verses.dart` + `byCategory` em `verses_gen.dart`
  - Store: `lib/services/store_products.dart` (ids) + procurar TEXTO VAZADO de outro app na `store_screen.dart` (ex.: "Indiretas Pesadas")
  - Ícone: ver `assets/icon/icon.png` (tem texto promocional? limpar) e inset em `mipmap-anydpi-v26/ic_launcher.xml`
- Devolver ao usuário uma TABELA de requisitos (estado atual x ação) antes de mexer.

## Os 9 blocos (executar em ordem, commit/push a cada um)

1. **Rebrand** → `developer='Phantom Tecnologia'` + `devUrl=...?id=Phantom+Tecnologia` em app_info; conferir cross-promo packages.
2. **R8 + proguard + NDK** → `isMinifyEnabled=true`+`isShrinkResources=true`+`proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"),"proguard-rules.pro")`; `ndkVersion="28.2.13676358"`; criar `proguard-rules.pro` (keep `com.dexterous.**`+`com.google.gson.**`+SerializedName+TypeToken senão notificação quebra no reboot).
3. **Splash + ícone** → limpar ícone (só a arte, sem texto) via PIL + `dart run flutter_launcher_icons` (PowerShell, não bash) + inset anydpi 16%→6%; criar `splash_screen.dart` (gradiente da marca + emoji/logo + "por Phantom Tecnologia"); `launch_background.xml` (drawable + drawable-v21) com gradiente da marca; **Android 12+**: criar `values-v31/styles.xml` + `values-night-v31/` com `windowSplashScreenBackground` (cor sólida) + `windowSplashScreenAnimatedIcon=@mipmap/ic_launcher` (ver [[splash-android12-gotcha]]).
4. **Cards + banner + polimento de UX** → repaginar `_CategoryTile` (Container boxShadow + Material clip + Stack com emoji marca-d'água + badge + seta + nome maxLines 2 + contagem); trocar banner por `getAnchoredAdaptiveBannerAdSize` em `didChangeDependencies`, `_failed→SizedBox.shrink`, placeholder `SizedBox(height:60)`.
   - **verse_tile (card da frase na categoria):** ADICIONAR um ícone **"Criar imagem"** (`Icons.image_rounded`) que abre `CreateScreen(initialText: shownText)` — pro usuário gerar a imagem/trocar o fundo direto da lista de frases (além do "Editar" que só mexe no texto). Import `../screens/create_screen.dart`.
   - **Aba "Mais" (more_screen):** NÃO listar cada app (cross-promo por item). Em vez disso: 1 item **"Mais apps da Phantom Tecnologia"** que abre a **URL do perfil da desenvolvedora no Play** = `AppInfo.devUrl`. **Confira que `devUrl` existe e aponta pro perfil; SE NÃO houver (ou estiver com NojaTools), defina** `static const devUrl = 'https://play.google.com/store/apps/developer?id=Phantom+Tecnologia';`. Adicionar também 1 item **"Lembrete e notificações"** que abre `SettingsScreen`. Manter Avaliar, Compartilhar e o "By: Phantom".
5. **Notificação clicável + reboot-safe** → manifesto: add `RECEIVE_BOOT_COMPLETED`+`VIBRATE`+os 2 receivers (Scheduled + Boot com BOOT_COMPLETED/MY_PACKAGE_REPLACED/QUICKBOOT_POWERON); `notification_service`: `onSelectMessage`+`_pendingLaunchPayload`+`takePendingLaunchPayload`+`getNotificationAppLaunchDetails`+`BigTextStyleInformation`+`payload:body`; criar `message_notification_screen.dart`; ligar no `main.dart` (rootNavigatorKey + `openMessageFromNotification` + `_RootGate` que ADIA a HomeShell 1 frame via `addPostFrameCallback`).
6. **Conteúdo + ASO** → **INVOCAR a skill `aso-playstore`** (é ela que rege título/breve/longa e a análise do TOP 1 — sempre executá-la aqui, não pular). Com base nela, criar CATEGORIAS COMPOSTAS grátis com nome carregando palavra-chave (ex.: "Indiretas para Status de WhatsApp"), 200+ frases cada (`_mix(A,B)` 13×16=208) + sementes; conferir se falta o termo-chave do nicho. Entregar a ASO em `STORE_LISTING.md`/arquivo na `logo`.
7. **(quando aplicável) Imagens/recurso extra** → se o nicho pede (aniversário → imagens de festa), gerar assets PNG offline + estender o modelo (ex.: `StoryBg.asset`) + ligar no editor + declarar em `pubspec` `assets:`.
8. **Build universal + screenshots** → bump versão; `flutter build appbundle --release --target-platform android-arm,android-arm64` (PowerShell); verificar 32-bit (`unzip -l | grep base/lib/armeabi-v7a/lib(flutter|app).so` = 2) e assinatura (`keytool -printcert -jarfile` = `16:BA:4C:7D...`, NÃO a debug `DA:4C`); capturar 5 telefone + 2 tablet.
9. **Entrega** → pasta de entregáveis = **`C:\Users\Particular\entregaveis_playstore`** (movida para fora do Desktop em 2026-08-07; era `Desktop\logo`). Colocar: AAB com "master" no nome (ex.: `appN-nome-master-vX.Y.Z.aab`) + nota (≤500c) + ASO (título/curta/longa) + ícone 512 (`icon_512_<slug>.png`) + capa 1024×500 (`capa_appN.png`) + `screenshots_appN/` (5 cel + 2 tab).
   - **Estilo da CAPA (padrão do app2):** gradiente da marca + decoração (emojis/corações do nicho) + aspas “ no canto sup. esq. + brilhos; **texto à ESQUERDA** (linha1 branca menor + palavra-chave grande DOURADA com contorno/brilho + tagline "…pra postar todo dia") e **mockup do celular à DIREITA** (print real do app = a captura da home, barra de status cortada, cantos arredondados + moldura escura fininha, leve rotação ~ -8° e sombra). Entregar SEMPRE com a nota da versão junto ([[entregar-aab-com-nota]]).

## Gotchas obrigatórios (não repetir erros)

- **git no bash dá "Permission denied"** → usar SEMPRE PowerShell para git. Push tokenizado: `git push https://x-access-token:TOKEN@github.com/bruuhviiper-dev/appN.git main` (não gravar token no remote). "NativeCommandError" no PowerShell é só o stderr do git, não é falha.
- **key.properties** (gitignored, não vem no clone) → copiar de outro app COM `Copy-Item` **sem ler** (contém senhas): `Copy-Item app6\android\key.properties appN\android\`. Assinatura correta SHA1 `16:BA:4C:7D...`.
- **Disco** é o gargalo (precisa ~7GB): matar `java`, apagar `build/` de outros apps + `~/.gradle/daemon`; se faltar, checar NDK duplicado em `C:\Android\Sdk\ndk` (fixar 28.2 e apagar a outra) e `C:\Android\Sdk\.temp`. NÃO apagar `~/.gradle/caches` inteiro (re-baixa 4GB e estoura de novo). Ver [[release-build-keystore]].
- **Screenshots**: device via `adb` em `C:\Android\Sdk\platform-tools\adb.exe`. Capturar com `adb shell screencap -p /sdcard/x.png` + `adb pull` (o `>` do PowerShell CORROMPE o PNG). Para telas SEM anúncio: desligar a rede (`adb shell svc wifi disable` + `svc data disable`, reativar no fim) ou modo avião. **CORTAR a barra de status** do device antes de compor (`dev.crop((0, 54, w, h))`) pra ficar limpo — estilo do app2 (o relogio/bateria/notificacoes reais do celular NAO devem aparecer). Cortar TAMBÉM a nav preta do sistema no rodapé (detectar linhas quase-pretas de baixo p/ cima) — mantém a nav DO APP. Compor com PIL (numpy p/ gradiente, Arial Black `ariblk.ttf`, sem emoji colorido no texto — vira "caixa"). Aspa decorativa “ **bem no topo/afastada** do texto (senão cobre a 1ª palavra da headline/título).
  - **GOTCHA tela apaga = re-bloqueia (PIN)**: se o screencap vier PRETO (~7KB) ou VAZIO (0 bytes), o device dormiu e o keyguard voltou. Checar `adb shell dumpsys deviceidle | grep mScreenOn` e `dumpsys window | grep isKeyguardShowing`. `svc power stayon true` + `input keyevent KEYCODE_WAKEUP` mantêm ligada; se `isKeyguardShowing=true` PEDIR ao usuário pra desbloquear (não dá pra digitar o PIN). Screenshot na tela de bloqueio = 0 bytes (bloqueado por segurança).
  - **GOTCHA popup da operadora (Claro etc.)**: durante a captura pode surgir um diálogo injetado pela operadora ("assine por R$X/semana", "Sending SMS"). **NUNCA tocar em OK** (confirmaria cobrança). Dismissar com `KEYCODE_BACK`. Não é do app.
  - **GOTCHA screencap deitado (paisagem)**: se o print sair 1600x720 (landscape) porque o celular está fisicamente deitado, `settings put system user_rotation 0` NÃO segura (o app segue o sensor e re-rotaciona ao reabrir). Correção CERTA e padrão: TRAVAR retrato no app — em `main()` após `setEnabledSystemUIMode`: `await SystemChrome.setPreferredOrientations([DeviceOrientation.portraitUp, DeviceOrientation.portraitDown]);` (import `package:flutter/services.dart`). Rebuild+reinstalar. Aplicar em TODOS os apps da família.
- **AdMob real**: se `_useTestAds=true`/IDs `0000`, pedir os blocos reais ao usuário (App ID + banner/intersticial/premiado/abertura), inserir e por `_useTestAds=false` + App ID no manifesto. Declarar AD_ID no Play (responder "Sim").
- **Android 12 splash**: launch_background gradiente é IGNORADO no API 31 → usar `values-v31` (ver bloco 3 e [[splash-android12-gotcha]]).

## Teste de visibilidade dos componentes (OBRIGATÓRIO antes de entregar)
Com **edge-to-edge** ligado, o conteúdo desenha SOB a barra de navegação do sistema → botões/itens no rodapé podem ficar **cortados** (bug real no app9: "Compartilhar texto" pela metade). Garantir **100% de visibilidade em qualquer device**:
- Toda tela **scrollável aberta como ROTA** (Criar/Editor, Loja, Ajustes, Categoria) deve somar o inset inferior no padding do `ListView`: `padding: EdgeInsets.fromLTRB(16, 12, 16, 28 + MediaQuery.of(context).viewPadding.bottom)` (tirar o `const`). Alternativa: envolver o corpo em `SafeArea`.
- **Validar no device** (print) que NADA fica cortado no topo (status bar) nem no rodapé (nav bar): abrir Criar, Loja, Ajustes e uma Categoria e conferir o último item/botão. Só entregar depois disso.

## Pós-entrega (limpeza)
Depois de finalizar um app, **apagar o clone `Desktop\appN`** (código fica no GitHub) — só depois de checar que é seguro (SHA local == SHA remoto via `git ls-remote`, working tree limpo). Usar `cmd /c "rmdir /s /q <path>"` (Remove-Item falha nos symlinks do Flutter). Manter só os apps em andamento + a pasta `entregaveis_playstore`. Ver [[workflow-commit-push-rebuild]].

## Entregáveis finais (checklist)
AAB master • 5 screenshots celular + 2 tablet • capa 1024×500 • ícone 512 • ASO (título ≤30 / breve ≤80 / longa ≤4000) • nota ≤500c • política `https://bruuhviiper-dev.github.io/politicas/<slug>.html` • categoria "Estilo de vida".

---

# APÊNDICE — Metodologia ASO completa (skill `aso-playstore` embutida)

> Cópia integral da skill `aso-playstore` para que este arquivo seja
> autossuficiente. Executar TODO este apêndice no bloco 6.

**Objetivo:** vincular o app ao MAIOR número possível de palavras-chave do nicho e entregar **Título + Descrição breve + Descrição longa** que ranqueiem no topo — modelando o **TOP 1 da categoria**. Sempre POTENCIALIZAR: cada categoria/tema vira keyword.

## Passo 1 — Nicho e categorias do app
- Identifique o tema principal (ex.: frases bíblicas, versículos, bom dia, indiretas, motivação, amor, aniversário).
- Liste **TODAS** as categorias internas do app contando no código (semente + gerador). Cada categoria = uma keyword a explorar.

## Passo 2 — Pesquisa REAL de keywords (obrigatório)
- Use **WebSearch** com o tema e variações: `"<tema> para status"`, `"<tema> para WhatsApp"`, `"mensagens de <tema>"`, `"<tema> do dia"`, `"frases de <tema>"`.
- Anote as variações que as pessoas realmente buscam.

## Passo 3 — Analisar o TOP 1 (e top 2–3) da categoria  ← NÃO PULAR, ESTUDO PESADO
- Descubra o app **#1** da categoria na Play Store BR (WebSearch `"<tema> apps"` / peça o link ou print ao usuário).
- **Foque na DESCRIÇÃO LONGA e na BREVE** deles. A página da Play é renderizada por JS e o **WebFetch TRUNCA** → NÃO ficar só na busca. **ESTUDO PESADO obrigatório: abrir a ficha do TOP 1 (e top 2–3) no NAVEGADOR (Claude in Chrome)** e ler a **descrição longa COMPLETA + a lista real de categorias**. Extrair tudo (get_page_text/read_page). Se o navegador não estiver disponível, pedir ao usuário para colar a descrição.
- **Comparar as categorias do TOP 1 com as do nosso app e INSERIR toda categoria relevante que faltar** (com 200+ frases, no padrão `_mix`). Modelar a descrição longa nas jogadas reais deles.
- Identifique **"o jogo" dos tops** (replicar o que for legítimo):
  - Abre com **número + benefício** ("+X frases", "editor de imagens", "grátis/offline/<ano>").
  - 2º parágrafo **empilha canais**: status do WhatsApp, bio do Instagram, Facebook, redes sociais + "funciona sem internet".
  - **Lista agrupada em blocos**, cada linha com a **categoria em negrito + enxurrada de sub-keywords**.
  - **Termos geográficos** (Brasil, Portugal, Angola, Moçambique).
  - **Freshness**: "atualizado para <ano atual>".
  - **Datas especiais** (Natal, Dia das Mães/Pais/Namorados, Páscoa...) quando existir conteúdo.
  - Prova social — **NÃO** copiar números falsos (downloads/anos/"tradicional há X anos").

## Passo 4 — Mapear categorias → keywords
- Para cada categoria, escreva a frase de busca real: `"<categoria> para status"`, `"<categoria> para WhatsApp"`, `"frases de <categoria>"`, `"mensagens de <categoria>"`.
- **Toda keyword citada precisa existir de verdade no app** (senão o usuário abre, não acha, e a nota cai).

## Passo 5 — Escrever (respeitar limites da Play)
- **Título** (≤30 caracteres): keyword principal + a 2ª mais forte.
- **Descrição breve** (≤80): keyword principal + canal (WhatsApp/status) + 3–4 categorias. Contar caracteres.
- **Descrição longa** (≤4000) na estrutura do TOP 1:
  1. Hook: número **real** + editor + grátis/offline/<ano>.
  2. Parágrafo de canais (status WhatsApp, bio Instagram, Facebook) + offline.
  3. Bloco `MAIS DE X ... EM Y CATEGORIAS` com bullets agrupados cobrindo **TODAS** as categorias (negrito + sub-keywords).
  4. Editor de imagem (status maker): Instagram Stories/WhatsApp/TikTok, fontes, cores, fotos.
  5. "Feito pro dia a dia": offline, notificação (frase/versículo do dia), dark mode, busca, cópia rápida, favoritos.
  6. Geo (Brasil, Portugal, Angola, Moçambique).
  7. CTA final com keyword + freshness.

## Regras invioláveis
- **Números sempre verdadeiros** — conte no código (categorias e frases). Nunca invente downloads/anos.
- Repetição **natural** da keyword principal (2–4×), sem virar spam.
- pt-BR. **Nota da versão** ("O que há de novo") ≤ **500 caracteres**.
- Se mudar o Título, lembrar: é o nome da **ficha** (pode diferir do nome sob o ícone).

## Entrega ASO (pronto pra colar no Play Console)
- **Título** (com contagem de caracteres) • **Descrição breve** (com contagem) • **Descrição longa** (bloco copiável) • **Nota da versão** curta • Resumo das keywords cobertas e da(s) jogada(s) do TOP 1 aplicadas.
