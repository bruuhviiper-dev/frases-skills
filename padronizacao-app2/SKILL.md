---
name: padronizacao-app2
description: >-
  Padrão ATUAL (2026) dos apps de frases/mensagens da Phantom Tecnologia,
  modelado no app2 "Frases e Status Prontos". Invoque quando o usuário disser
  "padronize o appN", "deixa o appN igual ao app2 / às frases para status",
  "padroniza como os outros" ou equivalente. Substitui a skill antiga
  `padronizacao-master` (que tem notificação clicável e caminhos antigos —
  NÃO seguir). Fonte-da-verdade viva = a pasta do app2; sempre copiar dela.
---

# Padronização app2 — apps de frases/mensagens (Phantom Tecnologia)

Modelo vivo = **`C:\Users\Particular\Desktop\Apps Phantom\app2 - Frases e Status Prontos`**.
Quando um detalhe estiver ambíguo, **abra o arquivo correspondente no app2 e copie** —
ele é a referência canônica (hoje em `v2.4.0+20`, `com.frasesstatus.frases_status`).

Trabalhe **parte por parte**, commit+push a cada bloco. Git e `flutter build` SEMPRE
pelo PowerShell (o Bash tool quebra o wrapper do flutter: "Unable to determine engine version").

## 0) Localizar o projeto

- Pastas ficam em `Desktop\Apps Phantom\appN - Nome Descritivo\` (o prefixo `appN` é só apelido interno).
- Os repos GitHub foram **renomeados pra kebab-case** (NÃO são mais `appN`): ver [[mapa-appN-para-app]] pro mapa. Ex.: app26 = `bruuhviiper-dev/frases-e-mensagens-evangelicas`. Se não tiver clone local, clonar pelo nome novo.
- `key.properties` é gitignored → copiar de outro app **sem ler** (tem senha): `Copy-Item "<outro>\android\key.properties" "<appN>\android\"`. Keystore compartilhado `C:/Users/Particular/keystore/upload.jks`, alias `upload`.

## 1) Levantamento (rodar primeiro, devolver tabela estado×ação)

Conferir cada pilar abaixo contra o app2 e listar o que falta ANTES de mexer. Checagens rápidas:
- Ads: `_useTestAds`, `interstitialEnabled`, `appOpenEnabled` em `lib/services/ads_service_mobile.dart`; App ID real no manifesto.
- Monetização: `StoreProducts.all` em `lib/services/store_products.dart`; como "Remover anúncios" aparece na UI (ícone? ou botão com rótulo?).
- Notificação: `lib/services/notification_service_mobile.dart` — body é genérico (`payload` nulo) ou vaza a frase (`payload: body` + `BigTextStyle`)?
- i18n: existe `lib/l10n/strings.dart` com `class T`? É PT-only ou multi-idioma?

## 2) O PADRÃO (os pilares — copiar do app2)

### A. Anúncios = SÓ BANNER
`ads_service_mobile.dart`: `_useTestAds = false`, **`interstitialEnabled = false`**, **`appOpenEnabled = false`** (o código do intersticial/app-open pode ficar lá, só desligado). Banner real `ca-app-pub-5880219350817278/...` (publisher da Phantom). App ID real no `AndroidManifest.xml`. Export condicional: `ads_service.dart` → `_mobile.dart`/`_stub.dart`. Declarar AD_ID no Play.

### B. Monetização = editor grátis + só "Remover anúncios"
- **Tudo do editor é grátis.** `store_products.dart`: `static List<StoreProduct> get all => [removeAds];` e nada mais (os outros produtos ficam como código morto). Produto `id: 'no_ads'`, `kind: ProductKind.removeAds`.
- **"Remover anúncios" é SÓ ÍCONE** no AppBar — um `IconButton` (ex.: `Icons.block_rounded` ou `Icons.workspace_premium_rounded`, tooltip "Remover anúncios") que abre `StoreScreen`. **NUNCA** um `FilledButton.icon`/`ElevatedButton` com rótulo de texto no corpo da tela. (Erro comum nos apps antigos — trocar pelo ícone.)

### C. Notificação diária = GENÉRICA (nunca vaza a frase)
Diretriz dura do usuário ([[notificacao-card-sync-frase-do-dia]]): o lembrete só convida a abrir ("Toque para ver a frase de hoje"), **nunca** mostra a frase (que pode divergir do card). **Copiar o `notification_service_mobile.dart` do app2** e ajustar só título/corpo por nicho. Regras:
- `scheduleDaily()` NÃO lê `PhraseData`/`VerseData` — só agenda título+corpo genéricos.
- `const NotificationDetails(...)` (sem `BigTextStyleInformation(body)`).
- **`payload` nulo/`''`** → tocar abre a home; o card certo aparece lá.
- Título/corpo **por idioma** via `switch (lang)` (ver o template; default = PT). Nos apps PT-only, só o `default`.
- No `main.dart`: `NotificationService.instance.lang = _resolveContentLang();` antes do `init()`.
- Manter o mesmo campo `lang` no `notification_service_stub.dart` (web) pra compilar.

### D. i18n (quando for traduzir)
UI multilíngue via `lib/l10n/strings.dart` (`class T`: `supported`, `locales`, `T.of(context)`, `T(code).t(...)`). `_resolveContentLang()` no main lê `platformDispatcher.locale`. Conteúdo (frases) por idioma. **Regra de idiomas** ([[diretrizes-i18n-global]]): título traduzido só em EN/ES; demais locales mantêm título PT; notificação genérica localizada; aba "Mais apps" só em PT. Apps PT-only não precisam do `T`.

### E. Splash + ícone
Ícone limpo (só a arte, sem texto promocional) via `flutter_launcher_icons` (PowerShell). Splash com gradiente da marca + "por Phantom Tecnologia". **Android 12+**: `values-v31/styles.xml` + `values-night-v31/` com `windowSplashScreenBackground` + `windowSplashScreenAnimatedIcon` (o gradiente do `launch_background` é ignorado no API 31 — ver [[splash-android12-gotcha]]).

### F. UX
- Banner ancorado no rodapé da home E das listas (shell global `Column([Expanded(...), Banner])`; `category_screen` com `bottomNavigationBar`). No-fill vira `SizedBox.shrink()`.
- **SafeArea / insets**: toda rota scrollável soma `MediaQuery.of(context).viewPadding.bottom` no padding (edge-to-edge corta botões no rodapé senão).
- **Retrato travado**: `SystemChrome.setPreferredOrientations([portraitUp, portraitDown])` no `main()`.
- **Sem contagem de frases** nos cards (só o nome).
- Aba "Mais": um item **"Mais apps da Phantom Tecnologia"** → `AppInfo.devUrl` (`https://play.google.com/store/apps/developer?id=Phantom+Tecnologia`); NÃO listar app por app.
- `verse_tile`/card da frase: ícone "Criar imagem" (`Icons.image_rounded`) → `CreateScreen(initialText: ...)`.

### G. Build assinado
- **`$env:GRADLE_USER_HOME = 'E:\gradle_home'`** antes de buildar (C: enche; ver [[release-build-keystore]]). Env não persiste entre chamadas — setar sempre.
- `flutter build appbundle --release` (PowerShell). `minify`+`shrink` on; `targetSdk`/`compileSdk` = `flutter.*` (já vão a 36).
- Verificar assinatura do AAB com **jarsigner** (apksigner não lê .aab): `jarsigner -verify -verbose:summary <aab>` deve dar `jar verified` e `CN=Bruno Diresta` (cert upload SHA256 `12:C1:B5:BD...`).
- Bump de versionCode > qualquer já enviado à Play.

## 3) Gotchas

- **Update no device**: NÃO dá pra `adb install -r` por cima de app vindo da Play (a Play re-assina com chave do Google ≠ upload → `INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Pra testar local: `adb uninstall <appId>` antes. O **moto e22 (0081084411) tem USB instável** (cai em qualquer transferência) — usar cabo bom/adb Wi-Fi, ou testar via faixa interna da Play.
- **Disco**: C: pequeno; Gradle já aponta pro E:. Matar `java` entre builds; não apagar `~/.gradle/caches` inteiro.
- **Ruído de git**: `android/.kotlin/` e `generated_plugin_registrant.*` reaparecem pós-build — gitignorar o `.kotlin`, commitar os registrants.
- **Push**: funciona com a credencial salva; "NativeCommandError" no PowerShell é só o stderr do git, não é falha (conferir a linha `->  main`).

## 4) Conteúdo + ASO + Entrega
- **Conteúdo/ASO**: invocar a skill **`aso-playstore`** (estudo do TOP 1, keywords, título/breve/longa). Categorias compostas grátis com keyword no nome, 200+ frases cada.
- **Entrega**: AAB assinado em `Desktop\_Entregaveis\` (movido da Apps Phantom p/ a raiz do Desktop em 2026-10-14; AABs de notificação em `_Entregaveis\AABs_notificacao_generica\`), **sempre com a nota da versão junto** ([[entregar-aab-com-nota]]) + ASO + ícone 512 + capa 1024×500 + 5 screenshots celular (sem anúncio — `svc wifi/data disable`; cortar barra de status). Política `https://bruuhviiper-dev.github.io/politicas/<slug>.html`.

## Checklist final
Só banner (sem interstitial/appopen) • editor grátis + só `no_ads` ícone • notificação genérica payload nulo • retrato travado + insets ok • ícone/splash marca + v31 • AAB assinado (jarsigner `CN=Bruno Diresta`) • versionCode bumpado • ASO (via `aso-playstore`) + nota + capa + 5 prints • commit+push.
