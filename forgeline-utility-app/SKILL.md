---
name: forgeline-utility-app
description: >-
  Template para criar novo app Android da linha Forgeline (utilitários offline-first, Tier 1/2).
  Dado: nome, slug, accent color e features — guia copiar :core:* do ScanForge, trocar identidade
  (package/cor/nome/ícone/ProductIds), definir free vs Pro, gerar ASO/paywall/onboarding no padrão
  da linha e entregar o pacote completo na Área de Trabalho (AAB + screenshots + ASO + legal).
  Invocar quando: "PDFForge", "FileForge", "SignForge", "novo app Forgeline" ou qualquer utilitário
  da linha. NÃO usar para apps de frases/mensagens em PT-BR (ver skill monetizacao-flutter).
---

# Forgeline — Skill: Novo App Utilitário

Fonte canônica e fonte da verdade = **`C:\Users\Particular\Desktop\forgeline-scanforge`** (ScanForge v1).
Quando um detalhe técnico estiver ambíguo, abra o arquivo correspondente no ScanForge e copie.
Trabalhe **em fases com commit por fase**. Builds e git SEMPRE via **PowerShell** (nunca Bash).
NUNCA hardcode preços, moedas ou strings fora de resources.

---

## A. Entrada esperada (coletar antes de iniciar)

Pedir ao usuário se não fornecido:
- **Nome do app** (ex.: `PDFForge`)
- **Slug** (ex.: `pdfforge`) — usado no package e ProductIds
- **Accent color** (ex.: `#DC2626`) — único token que muda por app no design system
- **Core feature** (ex.: "PDF reader, editor, annotations, form filler")
- **Free tier**: o que é grátis e qual é o limite (ex.: "open/view: unlimited; edit: 3/day")
- **Pro benefits**: 4–6 benefícios do paywall
- **Onboarding 3 telas**: título + subtítulo de cada

---

## B. O que NUNCA muda (copiar diretamente do ScanForge, sem modificação)

```
:core:common         # Result<T>, AppDispatchers, extensions, Clock, FileNameFormatter
:core:designsystem   # Tema Forgeline, Inter (bundled), Material Symbols Rounded, ForgeButton etc.
:core:ui             # EmptyState, ProBadge, ConfirmDialog, LoadingOverlay, StepIndicator
:core:billing        # BillingRepository, EntitlementManager, FreeTierLimits, ProductIds
:core:paywall        # PaywallScreen, PaywallViewModel, PaywallTrigger, PaywallConfig
:core:onboarding     # OnboardingScreen 3 telas parametrizável
:core:settings       # Settings base: assinatura, idioma, tema, App Lock, privacidade
:core:security       # AppLock (BiometricPrompt + PIN), CryptoManager (Tink), FLAG_SECURE
:core:storage        # FileStore (filesDir), ExportManager (MediaStore / SAF / FileProvider)
:core:analytics      # AnalyticsTracker interface + NoOpAnalyticsTracker (default)
:core:database       # Room DB base, migrations explícitas, exportSchema=true
:core:testing        # fakes: FakeBillingClientWrapper, FakeClock, TestDispatchers
```

**Regra de dependência:** `feature:*` depende de `core:*`. `core:*` NUNCA depende de `feature:*`.
Módulos `:core:*` não contêm nada específico do domínio do app (scanner, pdf tools, etc.).

**Princípios que NUNCA mudam:**
- Offline-first absoluto: nenhuma function principal depende de servidor
- Nenhuma chamada HTTP no app (Play Billing usa Play Store, não HTTP direto do app)
- Nenhum SDK de analytics, ads, attribution ou crash reporting de terceiros
- Sem hardcode de preços/moedas — sempre `ProductDetails.formattedPrice`
- targetSdk 36, minSdk 26, 16 KB page size obrigatório
- Países: Tier 1 + Tier 2 (sem Brasil no lançamento — identidade separada dos apps BR)
- Idiomas UI: `en` (padrão), `es`, `pt` — Inter bundled, sem downloadable fonts
- Tema claro e escuro; Dynamic Color desligado por padrão (preservar marca)

---

## C. O que MUDA por app (checklist completo)

```
[ ] Package: com.forgelinelabs.{slug}  |  applicationId debug: com.forgelinelabs.{slug}.debug
[ ] App name: res/values/strings.xml, values-es/, values-pt/
[ ] Accent color: substituir #2563EB → {newHex} em AppColors.kt e tokens de tema
[ ] Adaptive icon: foreground vetorial + background sólido + monochrome (Android 13+)
[ ] ProductIds: {slug}_pro  /  {slug}_pro_lifetime
[ ] FreeTierLimits: limites específicos deste app (centralizados, nunca espalhados no código)
[ ] AppConfigModule: ProProductName, paywallBenefits, onboardingPages, lifetimeEnabled
[ ] Feature modules: criar :feature/{função_principal} e outros específicos do domínio
[ ] strings.xml: todas as strings do domínio (nenhuma string hardcoded no código)
[ ] ASO: título, descrição, keywords — invocar skill aso-utility-global
[ ] Privacy Policy / Terms: gerar com novo nome em docs/
[ ] DATA_SAFETY.md: revisar SDKs do novo app
[ ] PRICING.md: mesmo padrão de preços da seção E
[ ] FORGELINE_STANDARD.md: adicionar o novo app à lista da linha
[ ] CLAUDE.md: atualizar com nome/função/accent do novo app
[ ] moreApps em TODOS os apps existentes: adicionar o novo app na lista
```

---

## D. AppConfig — injeção em :app

```kotlin
// :app/src/main/java/.../AppConfigModule.kt
@Module @InstallIn(SingletonComponent::class)
object AppConfigModule {
    @Provides @Singleton
    fun provideAppConfig(): AppConfig = AppConfig(
        appName         = R.string.app_name,
        proProductName  = "{AppName} Pro",
        accentColor     = Color(0xFF______),   // ex: 0xFFDC2626 para PDFForge
        lifetimeEnabled = false,               // ativar via flag quando pronto p/ testar
        paywallBenefits = listOf(
            PaywallBenefit(Icons.Outlined.TextFields, R.string.paywall_benefit_1),
            PaywallBenefit(Icons.Outlined.PictureAsPdf, R.string.paywall_benefit_2),
            // 4-5 benefícios no total
        ),
        onboardingPages = listOf(
            OnboardingPage(R.string.onboarding_1_title, R.string.onboarding_1_body, R.raw.anim_1),
            OnboardingPage(R.string.onboarding_2_title, R.string.onboarding_2_body, R.raw.anim_2),
            OnboardingPage(R.string.onboarding_3_title, R.string.onboarding_3_body, R.raw.anim_privacy),
        ),
        moreApps = listOf(
            // adicionar os outros apps da linha conforme forem lançados
            ForgelineApp("ScanForge", "com.forgelinelabs.scanforge", "PDF Scanner & OCR", ...),
        ),
    )
}
```

---

## E. Produtos de assinatura (padrão da linha)

| Tipo | Product ID | Base plan | Oferta |
|------|-----------|-----------|--------|
| Subscription | `{slug}_pro` | `weekly` (P1W) | — |
| | | `monthly` (P1M) | — |
| | | `annual` (P1Y) | `annual-trial-7d` (7 dias free, apenas novos assinantes) |
| In-app (non-consumable) | `{slug}_pro_lifetime` | — | controlado por `lifetimeEnabled` |

- Annual pré-selecionado no paywall. Badge "BEST VALUE · Save X%".
- Save% = `(weeklyAnnualized - annual) / weeklyAnnualized * 100` — calcular de `priceAmountMicros`.
- Grace period 7 dias + account hold ativados no Console.
- Lembrete de trial: WorkManager, 2 dias antes do fim, notificação local `POST_NOTIFICATIONS`.

**Preços de referência (hipóteses — configurar no Console, nunca no código):**

| Mercado | Weekly | Monthly | Annual (trial) | Lifetime |
|---------|--------|---------|----------------|---------|
| EUA/CA/AU/NZ/IE | $4.99 | $7.99 | $29.99 | $59.99 |
| Reino Unido | £4.49 | £6.99 | £27.99 | £54.99 |
| Zona do euro | €4.99 | €7.99 | €29.99 | €59.99 |
| CH/NO/SE/DK | ~+10–15% sobre USD | | | |
| PL/CZ/HU/RO | ~$2.49 eq. | ~$3.99 eq. | ~$17.99 eq. | ~$34.99 eq. |
| MX/CL/CO | ~$2.49 eq. | ~$3.99 eq. | ~$14.99 eq. | ~$29.99 eq. |
| Argentina | ~$1.49 eq. | ~$2.49 eq. | ~$9.99 eq. | ~$19.99 eq. |

---

## F. Paywall (sem dark patterns — regras invioláveis)

- **X visível desde o início** — nenhum fechar escondido, timer fake, countdown
- Preços 100% via `ProductDetails.formattedPrice` — NUNCA chumbar valor ou moeda
- Linha do tempo do trial: *Today: full access* → *Day 5: reminder* → *Day 7: charged*
- Offline → "Connect to internet to start trial — all free features work offline"
- Restore purchases visível (link no rodapé)
- Annual pré-selecionado; Weekly como alternativa
- Disclosure: preço exato, período, renovação automática, "Cancel anytime in Google Play"
- Link para Terms e Privacy no rodapé (telas locais no app)

Gatilhos (`PaywallTrigger`):
`ONBOARDING`, `FEATURE_TAPPED`, `LIMIT_REACHED`, `SETTINGS_UPGRADE`, `HOME_BANNER`

---

## G. Build requirements Android

```kotlin
// android/app/build.gradle.kts
android {
    compileSdk = 36
    defaultConfig { minSdk = 26; targetSdk = 36 }
    packaging {
        jniLibs { useLegacyPackaging = false } // Android 15+ 16 KB page size
    }
}
```

```xml
<!-- AndroidManifest.xml <application> -->
android:extractNativeLibs="false"
```

Toolchain mínimo: AGP ≥ 8.9.1, Gradle ≥ 8.11.1, Kotlin ≥ 2.1.0, Play Billing Library ≥ 8.x.
Para libs nativas (OpenCV etc.): confirmar `zipalign -c -P 16 -v 4` passa antes de publicar.

---

## H. Aba "More Apps" (outros apps da linha)

Toda tela de Settings deve ter seção **"More from Forgeline"**:

```kotlin
// :core:settings — componente reutilizável
@Composable
fun MoreAppsSection(apps: List<ForgelineApp>) {
    apps.forEach { app ->
        ForgeListItem(
            title = app.name,
            subtitle = app.shortDescription,
            leadingIcon = { AsyncImage(model = app.iconRes, ...) },
            onClick = { openPlayStore(app.playStoreUrl) }
        )
    }
}

data class ForgelineApp(
    val name: String,
    val packageName: String,
    val shortDescription: String,
    @DrawableRes val iconRes: Int,
    val playStoreUrl: String = "https://play.google.com/store/apps/details?id=$packageName",
)
```

**Ao lançar novo app:** atualizar `moreApps` em TODOS os apps existentes da linha.

---

## I. Privacy checklist (inegociável)

```
[ ] Nenhuma chamada HTTP no código do app (verificar com Android Network Profiler)
[ ] Nenhum SDK de analytics/ads — AnalyticsTracker sempre é NoOp no release
[ ] Verificar merged manifest: listar cada permissão e qual dep a trouxe
[ ] Avaliar publicar SEM INTERNET (forte argumento de marketing se possível)
[ ] dataExtractionRules (API 31+): excluir documentos/banco/chaves do Auto Backup
[ ] Timber com apenas DebugTree: nenhum conteúdo de documento nos logs de release
[ ] Arquivos do usuário em filesDir (nunca em external storage público)
[ ] FLAG_SECURE como opção no App Lock
[ ] Gerar docs/PRIVACY_AUDIT.md: cada permissão + origem (qual dep a trouxe)
[ ] Gerar docs/DATA_SAFETY.md: respostas honestas (verificar SDKs: ML Kit, Play Billing)
[ ] Gerar docs/PRIVACY_POLICY.md e docs/TERMS.md para hospedar (GitHub Pages)
```

---

## J. Delivery package (Área de Trabalho — só terminou quando isso existir)

```powershell
# Detectar Desktop
$desktop = [Environment]::GetFolderPath("Desktop")
# Pasta: nunca sobrescrever entrega anterior
$folder = "$desktop\{AppName}-Release-v1.0.0"
```

Estrutura exata:
```
{AppName}-Release-v1.0.0/
├── 01-builds/
│   ├── {App}-v1.0.0-release.aab      (AAB assinado para a Play Console)
│   ├── {App}-v1.0.0-release.apk      (universal, para testar no celular)
│   ├── {App}-v1.0.0-debug.apk        (com developer menu Pro/Free)
│   ├── mapping.txt                    (mapeamento R8 — subir na Play)
│   └── BUILD_INFO.md                 (versionCode, SHA-256, 16KB check, permissões)
├── 02-signing/
│   ├── upload-keystore.jks
│   ├── keystore.properties
│   └── IMPORTANT-BACKUP-THIS.md
├── 03-store-listing/
│   └── {locale}/title.txt + short.txt + full.txt + release_notes.txt
├── 05-screenshots/
│   └── {locale}/phone/01.png...08.png (1080×1920)
├── 06-graphics/
│   ├── icon-512.png
│   └── feature-graphic-1024x500.png
├── 07-legal/
│   ├── privacy-policy.md
│   └── terms.md
├── 08-play-console/
│   ├── data-safety.md
│   ├── subscriptions-setup.md        (product IDs, base plans, preços por país)
│   ├── countries.md                  (Tier 1 + Tier 2, sem Brasil)
│   └── launch-checklist.md
└── 09-source/
    └── {app}-source-v1.0.0.zip       (sem build/, .gradle/, keystore)
```

BUILD_INFO.md deve confirmar:
- targetSdk = 36
- Resultado do `zipalign -c -P 16 -v 4` (16KB alinhado ✓)
- Lista de todas as permissões no merged manifest final
- SHA-256 do AAB e do APK

---

## K. Fases de execução (seguir esta ordem, commit ao final de cada)

1. **Fundação** — projeto, version catalog (versões verificadas), build-logic, módulos vazios, Hilt, tema, NavHost, edge-to-edge, splash, strings en/es/pt, CI
2. **Armazenamento** — Room, FileStore, Home com CRUD, busca por nome, lixeira
3. **Core feature** — a função principal do app
4. **Exportação** — gerar outputs, share, SAF, MediaStore
5. **Billing e paywall** — EntitlementManager, produtos, paywall completo, onboarding, restaurar
6. **Features Pro** — tudo que fica atrás do paywall
7. **Segurança e settings** — App Lock, backup criptografado, Settings completas
8. **Polimento** — acessibilidade (TalkBack, contraste AA, 48dp), layouts adaptativos, baseline profiles, R8
9. **Release** — AAB assinado, delivery package completo
10. **Template** — atualizar FORGELINE_STANDARD.md, moreApps nos outros apps, CLAUDE.md

---

## L. Próximos apps da linha (backlog)

| App | Slug | Accent | Core feature |
|-----|------|--------|-------------|
| **ScanForge** | scanforge | #2563EB (blue) | ✅ APP 1 — PDF scanner + OCR |
| PDFForge | pdfforge | #DC2626 (red) | PDF reader, editor, anotações |
| FileForge | fileforge | #0D9488 (teal) | gerenciador de arquivos |
| SignForge | signforge | #7C3AED (purple) | assinatura de documentos |
| ReceiptForge | receiptforge | #D97706 (amber) | recibos e controle de despesas |
| IDForge | idforge | #0F766E (green) | cofre de documentos de identidade |
