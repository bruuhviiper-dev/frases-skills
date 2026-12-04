---
name: design-premium-frases
description: >-
  Reproduz o TEMPLATE PREMIUM de app de frases diárias (fundo navy #061426 +
  dourado #FFC02E, FOTOS de paisagem reais, quotes em serifa Playfair) modelado
  no app38 "Frases Diárias". Invoque quando o usuário disser "cria um app de
  frases premium", "usa o template premium / das frases diárias", "quero um app
  de frases com fotos e filtros igual o app38", ou equivalente. Entrega: 10+
  telas (splash, onboarding, home, categorias, detalhe, favoritos, pesquisa,
  ajustes, editor de imagem), i18n pronta p/ 64 idiomas, editor com filtros,
  compartilhar/criar imagem, review nativo, notificação genérica e widget.
  Diferente da skill `design-system-navy-gold` (app26, só UI sobre app existente):
  esta é um TEMPLATE COMPLETO com fotos, editor e localização de conteúdo.
---

# Template Premium — app de frases diárias (Phantom Tecnologia)

Fonte-da-verdade viva e canônica = **`C:\Users\Particular\Desktop\Apps Phantom\app38 - Frases Diarias`**.
Quando um detalhe estiver ambíguo, **abra o arquivo correspondente no app38 e copie**.
Referência visual: `Desktop\TEMPLATE-PREMIUM.png` e `Desktop\TEMPLATE PREMIUM TELAS.png`.
Projeto de origem documentado em [[app38-frases-diarias-premium]].

Trabalhe **em fases, com commit por fase**. Git e `flutter build` SEMPRE pelo **PowerShell**
(o Bash tool quebra o wrapper do flutter). **NUNCA** editar `.dart` com `Set-Content` do
PowerShell (corrompe acentos). Use Edit/Write. O device do usuário costuma cair/girar e
ficar com bateria baixa — **validar também por testes** (`flutter test`), não só no celular.

## Dependências (pubspec)
`flutter_localizations` (sdk) · `google_fonts` · `lucide_icons_flutter: ^4.0.1`
(NÃO `lucide_icons` — não compila) · `provider` · `shared_preferences` · `share_plus: ^12`
(API `SharePlus.instance.share(ShareParams(...))`) · `in_app_review` · `path_provider` ·
`gal` (salvar na galeria) · `flutter_local_notifications: ^18` + `home_widget: ^0.7`
(notif + widget, fase 8) · `google_mobile_ads: ^5.3` + `in_app_purchase: ^3.2` (ads + IAP, fase 9).
**NÃO** usar `flutter_timezone` (quebra o build — ver gotcha Gradle).

## Identidade visual
- Fundo: #061426 / #0A1D33; surfaces #102A43 / #153651; dourado #FFC02E / #E9A91A.
  Texto #FFFFFF / #B9C9D9; borda #294660. Tema CLARO também (ver `Palette`/`AppTheme`).
- Tipografia: **Plus Jakarta Sans** (UI) + **Playfair Display** itálico (as quotes) via google_fonts.
- Fotos de PAISAGEM reais (nascer do sol, montanhas, floresta, costa…) sobre gradiente
  escuro (scrim) p/ legibilidade. Dourado só nos destaques/ações/selecionados.

## Arquitetura a COPIAR do app38
### `lib/core/theme/`
- `app_colors.dart` — tokens + `class Palette` com `Palette.of(context)` (resolve claro/escuro
  pelo brightness). Telas de "chrome" (fundos sólidos, cards, nav, textos) usam `Palette.of`;
  telas sobre FOTO usam branco sobre scrim (iguais nos 2 temas). Dourado é const sempre.
- `app_spacing.dart` (AppSpacing + AppRadii). `app_text_styles.dart` (Playfair heroQuote/inspQuote
  + Jakarta appTitle/sectionTitle/body/caption/overline/nav…). `app_theme.dart` —
  `AppTheme.light()/dark()` via `_build(brightness)`.
### `lib/data/`
- `verses.dart` — CONTEÚDO POR IDIOMA: `_content = {'pt':{cat:[...8]}, 'en':{...}, 'es':{...}}`
  com **mesmo nº por categoria** entre línguas. `Verse(categoryId, index, text)` com `id = cat#index`
  ESTÁVEL (favoritos funcionam trocando idioma). `allFor(lang)`, `byCategory(lang,id)`,
  `ofToday(lang)` (determinística por dia), `byId(lang,id)`, `moreInspirations(lang)`. Fallback EN.
  6 categorias com ícone lucide + asset de foto. **Frases ORIGINAIS** (nunca copiar frases de terceiros).
- `landscapes.dart` — `hero`, `onboarding`, `inspiration[]`, `editorBackgrounds[]` (18 fotos),
  `editorIndexForCategory`.
### `lib/l10n/strings.dart`
- `class T` (mapa `lang -> chave -> texto`), `T.of(context)` com **fallback Locale('en')** (NÃO 'pt' —
  senão pisca português em device inglês). `T.lang`, `T.appName` = `_('app.name')` TRADUZIDO.
  `targetLanguages` (64 códigos) + `supportedLocales` + `resolve()`. `TDelegate`. Toda a UI via chaves.
### `lib/services/`
- `app_state.dart` — favoritos (SharedPreferences, ação positiva -> review) + preferências:
  themeMode, localeOverride, fontScale, notificationsOn, onboardingDone.
- `rate_prompt.dart` — in_app_review; `registerPositiveAction()` em SALVAR/FAVORITAR e compartilhar.
- `share_helper.dart` — compartilhar texto. `image_export.dart` — captura RepaintBoundary -> PNG,
  `share()` (share_plus XFiles) e `saveToGallery()` (gal).
### `lib/shared/widgets/`
home_header · verse_of_day_card (hero: foto+scrim+selo+quote+Compartilhar/Salvar) · category_card ·
category_grid (responsiva 2-3 col) · inspiration_card · section_header · app_bottom_nav (Início/
Categorias/Favoritos/Mais) · landscape_image (com fallback) · filter_chips · verse_list_card · brand_logo.
### `lib/screens/`
splash · onboarding (3 pág.) · home (`HomeBody`) · main_shell (IndexedStack 4 abas + FAB "Criar imagem")
· categories · category_verses · verse_detail (foto fullscreen + Compartilhar IMAGEM/Editar/Copiar/
Favoritar) · favorites (chips Todas/Texto/Por categoria + vazio) · search · settings (Idioma 64 /
Notificações / Tema claro-escuro / Tamanho fonte / Sobre/Compartilhar/Avaliar/Privacidade/Termos) ·
image_editor.
### `main.dart`
`Consumer<AppState>` -> MaterialApp com `theme/darkTheme/themeMode`, `locale: localeOverride`,
`onGenerateTitle: T.appName`, `supportedLocales`, `localeResolutionCallback`, e `builder` que aplica
o tamanho de fonte (`MediaQuery textScaler = systemScale * fontScale`). `home: SplashScreen()`.

## FOTOS reais (offline, grátis)
Baixar paisagens do Unsplash via Lorem Picsum (`https://picsum.photos/id/<ID>/1080/1620.jpg`,
licença livre p/ uso comercial) e EMBUTIR em `assets/landscapes/`. **Curar: só paisagens, sem
pessoas/animais/objetos** (conferir num mosaico antes). IDs limpos usados: 1037,29,10,1057,1043,
1039,1047,1018,1061,1015,1022 (hero/categorias/insp) + 1016,1029,1036,1038,1041,1056,1064,1051 (editor).

## Editor de imagem (criar/editar/compartilhar)
`image_editor_screen.dart`: preview 4:5 em RepaintBoundary (foto + scrim + frase Playfair + marca
`T.appName`), seletor de 18 fundos, FILTROS estilo Canva — Cool/Warm/Sunset = `ColoredBox` de cor
translúcida (tint ~0x40-0x44) por cima da foto; Vintage = sépia e P&B = cinza via `ColorFilter.matrix`.
Botões Compartilhar imagem (`ImageExport.share`) e Salvar (`ImageExport.saveToGallery`). Entradas:
FAB na Home (só aba 0) + ação "Editar" no Detalhe; o "Share" do Detalhe compartilha a IMAGEM capturada.

## Fase 8 — NOTIFICAÇÃO GENÉRICA + WIDGET (implementado no app38)
- **Notificação diária GENÉRICA** (`NotificationService`, flutter_local_notifications): usar
  `periodicallyShow(RepeatInterval.daily, androidScheduleMode: inexactAllowWhileIdle)` — SEM fuso
  e SEM alarme exato. Texto GENÉRICO e localizado (`notifBody`: "Toque para ver a sua frase de hoje"),
  NUNCA revela a frase — ver [[notificacao-card-sync-frase-do-dia]]. Toggle em Configurações pede
  permissão (`requestNotificationsPermission`) e agenda/cancela; `main` reagenda no startup. Android:
  POST_NOTIFICATIONS + RECEIVE_BOOT_COMPLETED + receivers de reboot + **core library desugaring**
  (`isCoreLibraryDesugaringEnabled=true` + `coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")`).
  **NÃO usar `flutter_timezone`** — quebra o build (ver gotcha Gradle). `periodicallyShow` dispensa fuso.
- **Widget de tela inicial** (`WidgetService` + `home_widget`): `QuoteWidgetProvider.kt` extends
  `HomeWidgetProvider`, monta **RemoteViews NATIVO** (NÃO renderFlutterWidget/foto — trava em loop, ver
  [[home-widget-renderflutterwidget-gotcha]]) a partir de `quote_text`/`app_name` gravados pelo Flutter.
  Layout navy/dourado (res/layout) + quote_widget_info (res/xml) + drawable + receiver no manifest.
  `main` grava a frase do dia no idioma via `HomeWidget.saveWidgetData` + `updateWidget` no startup.

## Fase 9 — MONETIZAÇÃO (AdMob + IAP + consentimento; implementado no app38)
- **AdMob** (`google_mobile_ads`, `AdsService`): 5 formatos — abertura, banner, intersticial, NATIVO,
  premiado. APP ID no manifest (`com.google.android.gms.ads.APPLICATION_ID`, OBRIGATÓRIO senão trava).
  `_useTestAds` (IDs de teste do Google p/ validar sem clicar no próprio real) vs IDs reais. TRAVAS
  anti-incômodo: app-open só no RESUME (4min + suprime após intersticial); intersticial a cada ~10
  trocas de aba + 90s (nunca no editor/compartilhar); banner só nas telas de LISTA; nativo 1x no feed
  (NativeTemplateStyle, SEM factory nativa); premiado OPT-IN. Tudo some p/ quem tem no_ads.
- **IAP** (`in_app_purchase`): `PurchaseService` + `StoreProducts` com produto único **`no_ads`**
  (compra única não-consumível, MESMO id do app2/app26). AppState: entitlements + `adsRemoved` +
  `grantTemporaryPro(24h)` (rewarded "24h sem anúncios"). PREÇO 100% da Play (`ProductDetails.price`,
  fallback ''); **NUNCA chumbar moeda/R$**. StoreScreen "Remover anúncios" (comprar/vídeo 24h/restaurar),
  entrada em Configurações. Widgets `banner_ad`/`native_ad` (somem sem anúncios, `hide AppState` no import
  do google_mobile_ads p/ evitar conflito de nome).
- **Consentimento UMP/GDPR** (`ConsentService`): `ConsentInformation.requestConsentInfoUpdate` +
  `ConsentForm.loadAndShowConsentFormIfRequired`, depois inicia os anúncios. Nunca bloqueia (erro → segue).
  No `main`: consent → `AdsService.init()`; `PurchaseService.init(appState)`; sincroniza `adsRemoved`.
- Publicação (usuário faz): configurar formulário de consentimento no AdMob; criar produto `no_ads` no
  Play Console; app-ads.txt compartilhado já cobre.

## i18n p/ 64 idiomas
UI 100% via `T` (sem texto fixo). NOME do app localizado (`app.name` + launcher `@string/app_name`
em `android/app/src/main/res/values{,-pt-rBR,-es}/strings.xml`). CONTEÚDO por locale em `_content`
(hoje pt/en/es; demais caem no EN). Frases SEMPRE originais. Tradução dos demais idiomas é um
esforço faseado por tier (FR/DE/IT -> RU/AR/HI/ID/JA…), UI + ~48 frases por idioma.

## Review (padrão)
`RatePrompt.registerPositiveAction()` em salvar/favoritar e compartilhar; limiar 3; cartão nativo
(`in_app_review`) com fallback p/ a ficha da Play.

## Gotchas de build (Android) — IMPORTANTES
- **Gradle 9 / AGP 9** (gerados pelo Flutter novo) QUEBRAM o `google_mobile_ads`
  ("Could not get unknown property 'all' for configuration container") e outros plugins.
  Fix: fixar par ESTÁVEL em `android/settings.gradle.kts` + `gradle-wrapper.properties`:
  **AGP 8.9.1 + Gradle 8.11.1 + Kotlin 2.1.0**. (AGP 8.7 é velho demais: `androidx.core:1.17.0`
  exige AGP 8.9.1+.) Baixar o Gradle na 1ª vez demora bastante.
- **flutter_timezone** (qualquer versão recente) causa "Inconsistent JVM-target (Java 11 vs
  Kotlin 1.8)". Evitar; usar `periodicallyShow` (daily) que não precisa de fuso.
- **AppState ambíguo**: `google_mobile_ads` exporta um `AppState`. Nos widgets de ads, importar
  `package:google_mobile_ads/google_mobile_ads.dart' hide AppState`.
- **AdMob APP ID** no manifest é OBRIGATÓRIO (app trava no `MobileAds.initialize()` sem ele).

## Entrega
Fases com commit (git `main`). Relatório: telas criadas, componentes, integrações, testes REAIS
(`flutter analyze` limpo + `flutter test`), validação no device (ciente da instabilidade) e pendências.
AAB/entrega conforme [[entregar-aab-com-nota]] e [[pasta-unica-aabs]] quando for publicar.
