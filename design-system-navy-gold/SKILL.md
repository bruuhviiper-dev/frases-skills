---
name: design-system-navy-gold
description: >-
  Aplica o DESIGN SYSTEM "navy + gold" (Material 3) da Phantom Tecnologia em
  TODO um app Flutter de frases/mensagens/versículos, modelado no app26 "Frases
  e Mensagens Evangélicas". Invoque quando o usuário disser "aplica o design
  system no appN", "deixa o appN com o visual do evangélicas", "moderniza o
  appN com navy/gold", "redesenha o appN igual ao app26" ou equivalente. Muda
  SÓ a interface (cores, tipografia, espaçamento, componentes, ícones) sem tocar
  na lógica de negócio. Complementa a skill padronizacao-app2 (que cuida de
  ads/IAP/notif/ASO); esta cuida do VISUAL. Fonte-da-verdade viva = app26.
---

# Design System navy + gold (Material 3) — Phantom Tecnologia

Modelo vivo e canônico = **`C:\Users\Particular\Desktop\Apps Phantom\app26 - Frases e Mensagens Evangelicas`**.
Quando um detalhe estiver ambíguo, **abra o arquivo correspondente no app26 e copie** — é a referência.
Repo: `github.com/bruuhviiper-dev/frases-e-mensagens-evangelicas` (ver [[mapa-appN-para-app]]). Projeto de origem documentado em [[app26-design-system]].

Trabalhe **em etapas, com commit LOCAL por etapa** (sem push até o usuário validar). Git e `flutter build`
SEMPRE pelo **PowerShell** (o Bash tool quebra o wrapper do flutter). **NUNCA** editar `.dart` com
`Set-Content -Encoding utf8` do PowerShell — corrompe acentos (mojibake "anÃºncios"). Use a tool Edit/Write;
se corromper, `git checkout -- <arquivo>` e refaça pela Edit.

## REGRAS DE OURO (não negociáveis)
- Mude **só a interface** (cores, tipografia, espaçamento, componentes, ícones).
- **NÃO** altere a lógica: AdMob, compra "remover anúncios" (IAP/no_ads), notificações, favoritos,
  banco/arquivos de frases, criador de imagens, compartilhamento, navegação.
- O botão **"remover anúncios" continua na barra superior**.
- Os **templates das imagens geradas/exportadas** pelo usuário NÃO mudam de aparência (o `RepaintBoundary`
  do editor permanece idêntico; só troque `AppTheme.gradient(...)` → `AppGradients.of(...)`, que renderiza igual).
- Respeite a estrutura de pastas e o gerenciador de estado existentes.

## Dependências (pubspec)
- `google_fonts: ^6.2.1` — Plus Jakarta Sans (UI) + Lora (frases).
- `lucide_icons_flutter: ^4.0.1` — ícones. **CUIDADO**: `lucide_icons` 0.257 NÃO compila (estende `IconData`
  final). Usar `lucide_icons_flutter`; import `package:lucide_icons_flutter/lucide_icons.dart`; classe `LucideIcons`.
- `provider` (ou o state manager já usado).

## Arquitetura a COPIAR do app26
Copie as pastas inteiras e adapte textos/ids ao app alvo:

### `lib/core/theme/` (tokens — nenhuma tela usa cor/tamanho "solto")
- `app_colors.dart` — marca navy `#001A47`, navyLight `#0B3A8C`, gold `#F5B82E`; claro (bg `#F3F6FC`,
  surface `#FFF`, textPrimary `#0B1530`, textMuted `#55607A`, border `#E3E8F3`, navPill `#DCE6FA`);
  escuro (dBackground `#0A1224`, dSurface `#121C33`, …); `adsButtonBg` = gold 22%; `onGradientSurface` = branco 18%.
- `app_spacing.dart` — `AppSpacing` (x1..x8, screenPadding 20, cardGap 12, categoryCardHeight 120, minTouch 44)
  e `AppRadii` (verseCard 24, categoryCard 20, iconChip 12, pill 22, sheet 24, button 16).
- `app_gradients.dart` — `AppGradients.of(colors)` (135° topLeft→bottomRight) + paleta nomeada
  (verseOfDay navy, fe, amor, gratidao, esperanca, bomDia, boaNoite…) e `byIndex`.
- `app_text_styles.dart` — `AppTextStyles` com Plus Jakarta Sans (barTitle/sectionTitle 18-700, categoryName,
  caption, button, body, overline 12-700 spacing .08em, navActive/navInactive) e Lora (verseHighlight 22/32,
  verseBody 17/26). **Sem cor** — a cor vem do tema ou de `.copyWith(color:)` sobre gradiente.
- `app_theme.dart` — `AppTheme.light([accent])` / `dark([accent])` (accent IGNORADO: marca fixa navy/gold).
  `ColorScheme.fromSeed(navy)` + textTheme + appBarTheme + botões (FilledButton navy pill, Outlined, Text navyLight)
  + snackBar/bottomSheet/dialog (`DialogThemeData`).
- `category_style.dart` — `categoryStyle(id, index)` → `CategoryStyle(gradient, ícone lucide)` por categoria
  (ex.: fé→cross, amor→heart, gratidao→star, esperanca→sunrise, bomdia→sun, boanoite→moon…). **Adapte os ids
  às categorias do app alvo.**

### `lib/shared/widgets/` (componentes)
- `buttons.dart` — IconPillButton (44px, Tooltip+Semantics), PrimaryButton, SecondaryButton, GradientPillButton (branco 18% sobre gradiente).
- `app_top_bar.dart` — chip-logo (gradiente navy + ícone gold) + título + IconPillButtons [remover-anúncios (ban), sino, lua/sol]. Params: onRemoveAds, onNotifications, onToggleTheme, isDark, showRemoveAds.
- `verse_card.dart` — card "Frase do dia" rico: gradiente verseOfDay + brilho radial gold/branco + watermark lucide + overline gold + frase em Lora + GradientPillButton "Ver mais" + copiar/compartilhar.
- `category_card.dart` — card de categoria: gradiente + brilho + watermark do ícone + scrim + chip-ícone 40 (branco 18%) + arrow + nome + "N frases". Semantics.
- `category_grid.dart` — GridView 2 colunas, mainAxisExtent 120, gap 12, shrinkWrap+NeverScrollable.
- `app_bottom_nav.dart` — 5 abas, altura 72, surface + borda topo, pílula ativa 56×32 navPill.
- `section_header.dart` — título + "Ver todas" opcional (navyLight).

### `main.dart`
- `import 'core/theme/app_theme.dart'`; `theme: AppTheme.light(...)`, `darkTheme: AppTheme.dark(...)`.
- HomeShell usa `AppBottomNav` (preserve o setState + `registerActionAndMaybeShow` + BannerPlaceholder existentes).
- Splash hide status bar no `_RootGate` (SystemChrome.manual durante splash; conta 2s do 1º frame via addPostFrameCallback).

## ETAPAS (commit local em cada uma)
0. **Diagnóstico**: listar telas em `lib/screens/`, o state manager, imports de tema antigo (`data/app_theme`), emojis de UI.
1. **Tokens**: criar `lib/core/theme/*` (copiar do app26, ajustar paleta/categorias). `main` passa a importar daqui.
2. **Componentes**: criar `lib/shared/widgets/*` (copiar do app26, ajustar título/ícone da marca).
3. **Telas**: migrar cada tela p/ tokens+componentes. Remover `Color()` soltos e **emojis da UI** (emoji DENTRO
   das frases/compartilhamento fica). Trocar ícones Material → lucide. Remover imports de `data/app_theme`.
   Telas típicas: home, lista/categoria, favoritos, imagens (galeria), **criar (editor)**, loja, mais, settings,
   notificação, splash.
4. **Fundos temáticos do NICHO**: os fundos herdados costumam ser de OUTRO tema (ex.: casais do app de amor).
   Gerar arte do nicho via PIL (ver `scratchpad/gen_ev_bgs.py` e `gen_ev_imgbgs.py` do app26 como base —
   cruz/pomba/Bíblia/amanhecer/vitral p/ evangélico; adapte ao nicho alvo) em `assets/backgrounds/`,
   apontar `ImageBackgrounds`/`StoryBg` p/ os novos e **apagar os órfãos** (com OK do usuário).
5. **Limpeza + QA**: apagar `lib/data/app_theme.dart` órfão; `flutter analyze` limpo; corrigir `test/widget_test.dart`
   obsoleto (MyApp) → sanity test; a11y (Semantics/tooltip já nos componentes), contraste, fontes grandes.
   Validar no device (ícone/splash/telas/fundos/rewarded/no_ads). Build release + bump versionCode + nota com tags.

## Monetização do editor (padrão app2, se o usuário pedir)
- Base grátis (1ª fonte/cor/formato + todos os fundos). Recursos PRO (fontes, cores, formatos, sua foto,
  assinatura, salvar HD) liberados por **vídeo premiado 24h** (`AppState.grantTemporaryPro`) **ou para sempre**
  por quem compra "remover anúncios" (`adsRemoved` ⟹ `_pro` true e `canRemoveWatermark` true).
- Badge **PRO** só nas seções realmente gated (os fundos ficam sem selo — `_proLabel(..., locked:false)`).
- Compartilhar imagem/texto é **sempre grátis** (viral; a marca d'água no free ajuda o alcance).
- Caps anti-incômodo: intersticial a cada ~10 ações + 90s; app-open só no resume (nunca cold start) + ~4min;
  suprimir anúncio DUPLO (app-open não dispara logo após intersticial/premiado).

## Entrega
Relatório do que mudou por tela, novos tokens/widgets, cores/emojis mantidos (e por quê), lista de commits,
AAB em `Desktop\_Entregaveis\AABS\<Nome>_vX_PUBLICAR.aab` + nota. Ver [[entregar-aab-com-nota]] e [[pasta-unica-aabs]].
