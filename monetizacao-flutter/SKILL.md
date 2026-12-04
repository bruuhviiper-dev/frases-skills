---
name: monetizacao-flutter
description: >-
  Padrão completo de monetização AdMob para APPS DE FRASES/MENSAGENS Flutter (Beggins Apps).
  Aplica: 5 formatos AdMob + IDs reais, mediação Meta/Unity/AppLovin,
  rewarded em 2 pontos (StoreScreen + card principal), RatePrompt multi-janela,
  SCREENSHOT_MODE e IAP no_ads. Modelado no app4 v2.4.0+22 e app5 v1.6.1+15.
  NÃO usar em jogos, utilitários ou outros tipos de app.
  Invocar quando: "adicionar monetização", "otimizar anúncios", "adicionar rewarded",
  "adicionar mediação", "aplicar padrão do app4/app5" em um app de frases/mensagens.
---

# Monetização Flutter — padrão Beggins Apps

Fonte viva = **`C:\Users\Particular\Desktop\Apps Phantom\app4 - Mensagens de Bom Dia, Tarde e Noite`**.
Quando um detalhe estiver ambíguo, abrir o arquivo correspondente no app4 e copiar.
Commits por fase. Git e flutter SEMPRE pelo **PowerShell**.

---

## 1. Dependências (pubspec.yaml)

```yaml
dependencies:
  google_mobile_ads: ^5.3.1   # NÃO usar ^9+ — quebra com AGP 8.x
  in_app_purchase: ^3.2.0
```

> **Gotcha AGP**: AGP 9 / Gradle 9 quebram `google_mobile_ads` ("unknown property 'all'").
> Fixar sempre: **AGP 8.9.1 + Gradle 8.11.1 + Kotlin 2.1.0** em `settings.gradle.kts`.

---

## 2. Android — build.gradle.kts

```kotlin
android {
    compileSdk = 36
    defaultConfig {
        targetSdk = 36
        minSdk = flutter.minSdkVersion
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
        isCoreLibraryDesugaringEnabled = true
    }
    packaging {
        jniLibs {
            useLegacyPackaging = false // Android 15+ 16 KB page size requirement
        }
    }
}

kotlin {
    compilerOptions { jvmTarget = org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17 }
}

dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
    // AdMob Mediation — aumenta eCPM via demanda extra
    implementation("com.google.ads.mediation:facebook:6.18.0.0")   // Meta Audience Network
    implementation("com.google.ads.mediation:unity:4.12.1.0")       // Unity Ads adapter
    implementation("com.unity3d.ads:unity-ads:4.12.1")              // Unity Ads SDK (obrigatório)
    implementation("com.google.ads.mediation:applovin:12.5.0.0")    // AppLovin MAX
}
```

---

## 3. ProGuard (proguard-rules.pro)

Adicionar ao final do arquivo existente:

```pro
# AdMob Mediation — R8 missing classes
-dontwarn com.facebook.infer.annotation.Nullsafe$Mode
-dontwarn com.facebook.infer.annotation.Nullsafe
-dontwarn com.unity3d.ads.IUnityAdsInitializationListener
-dontwarn com.unity3d.ads.IUnityAdsLoadListener
-dontwarn com.unity3d.ads.IUnityAdsShowListener
-dontwarn com.unity3d.ads.IUnityAdsTokenListener
-dontwarn com.unity3d.ads.UnityAds$UnityAdsInitializationError
-dontwarn com.unity3d.ads.UnityAds$UnityAdsLoadError
-dontwarn com.unity3d.ads.UnityAds$UnityAdsShowError
-dontwarn com.unity3d.ads.UnityAds
-dontwarn com.unity3d.ads.UnityAdsLoadOptions
-dontwarn com.unity3d.ads.UnityAdsShowOptions
-dontwarn com.unity3d.ads.metadata.MediationMetaData
-dontwarn com.unity3d.ads.metadata.MetaData
-dontwarn com.unity3d.services.banners.**
```

---

## 4. AndroidManifest.xml

```xml
<!-- Tag <application> — atributos obrigatórios -->
<application
    android:extractNativeLibs="false">
    <!-- Android 15+: libs .so ficam não-extraídas → alinhadas a 16KB no APK/AAB -->

    <!-- OBRIGATÓRIO — app trava sem o APP ID -->
    <meta-data
        android:name="com.google.android.gms.ads.APPLICATION_ID"
        android:value="ca-app-pub-XXXXXXXXXXXXXXXXXX~XXXXXXXXXX"/>
</application>

<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

---

## 5. AdsService (lib/services/ads_service.dart)

Padrão completo com 5 formatos + SCREENSHOT_MODE + controles de frequência:

```dart
class AdsService with WidgetsBindingObserver {
  AdsService._();
  static final AdsService instance = AdsService._();

  static const bool _useTestAds = false; // NUNCA clicar nos próprios ads reais

  // IDs de teste oficiais Google
  static const _testBanner       = 'ca-app-pub-3940256099942544/6300978111';
  static const _testInterstitial = 'ca-app-pub-3940256099942544/1033173712';
  static const _testRewarded     = 'ca-app-pub-3940256099942544/5224354917';
  static const _testAppOpen      = 'ca-app-pub-3940256099942544/9257395921';
  static const _testNative       = 'ca-app-pub-3940256099942544/2247696110';

  // IDs reais (substituir pelo publisher do app)
  static const _realBanner       = 'ca-app-pub-XXXXXXXX/XXXXXXXXXX';
  static const _realInterstitial = 'ca-app-pub-XXXXXXXX/XXXXXXXXXX';
  static const _realRewarded     = 'ca-app-pub-XXXXXXXX/XXXXXXXXXX';
  static const _realAppOpen      = 'ca-app-pub-XXXXXXXX/XXXXXXXXXX';
  static const _realNative       = 'ca-app-pub-XXXXXXXX/XXXXXXXXXX';

  static const _screenshotMode = bool.fromEnvironment('SCREENSHOT_MODE');

  // App-open: só no resume, trava 3min, pula 1ª abertura
  bool appOpenEnabled = true;
  // Interstitial: a cada N ações + 60s mínimo
  bool interstitialEnabled = true;
  static const int interstitialEvery = 8;

  void init() {
    if (_screenshotMode || _initialized || !_supported) return;
    _initialized = true;
    MobileAds.instance.initialize();
    WidgetsBinding.instance.addObserver(this);
    if (interstitialEnabled) _preloadInterstitial();
    if (appOpenEnabled) _loadAppOpen();
  }

  // showRewarded: retorna true se o usuário ganhou a recompensa
  Future<bool> showRewarded(void Function() onReward) async { ... }
  void registerActionAndMaybeShow() { ... } // intersticial
  void maybeShowAppOpen() { ... }           // app-open no resume
}
```

Copiar implementação completa do app4: `lib/services/ads_service.dart`.

---

## 6. Rewarded — 2 pontos de gatilho

### 6a. StoreScreen (lib/screens/store_screen.dart)
Botão "Assistir anúncio → 24h sem anúncios" antes do botão de compra permanente.

```dart
import '../services/ads_service.dart';

class StoreScreen extends StatelessWidget {
  static const _screenshotMode = bool.fromEnvironment('SCREENSHOT_MODE');

  // No ListView, ANTES do FilledButton de compra:
  if (!removed && !_screenshotMode) ...[
    SizedBox(
      width: double.infinity,
      child: OutlinedButton.icon(
        style: OutlinedButton.styleFrom(padding: const EdgeInsets.symmetric(vertical: 14)),
        onPressed: () async {
          final ctx = context;
          final shown = await AdsService.instance.showRewarded(
              () => ctx.read<AppState>().grantTemporaryPro(const Duration(hours: 24)));
          if (!ctx.mounted) return;
          ScaffoldMessenger.of(ctx).showSnackBar(
              SnackBar(content: Text(shown ? t.proGranted24h : t.adLoading)));
          if (shown && ctx.mounted) Navigator.of(ctx).pop();
        },
        icon: const Icon(Icons.play_circle_outline_rounded),
        label: Text(t.watchAdUnlock24h),
      ),
    ),
    const SizedBox(height: 10),
  ],
```

### 6b. Card principal da home (home_screen.dart ou equivalente)
Chip abaixo dos botões de ação do card da mensagem/frase do dia.
Só para usuários sem ads removidos e sem PRO temporário ativo.

```dart
// No State do card, declarar:
static const _screenshotMode = bool.fromEnvironment('SCREENSHOT_MODE');

// No build(), ler o estado:
final state = context.watch<AppState>();

// No Column do card, como último filho:
if (!state.adsRemoved && !state.hasTemporaryPro && !_screenshotMode)
  Padding(
    padding: const EdgeInsets.only(top: 4),
    child: SizedBox(
      width: double.infinity,
      child: OutlinedButton.icon(
        onPressed: () async {
          final appState = context.read<AppState>();
          final messenger = ScaffoldMessenger.of(context);
          final shown = await AdsService.instance.showRewarded(
              () => appState.grantTemporaryPro(const Duration(hours: 24)));
          if (!mounted) return;
          messenger.showSnackBar(
              SnackBar(content: Text(shown ? t.proGranted24h : t.adLoading)));
        },
        icon: const Icon(Icons.play_circle_outline_rounded, size: 18),
        label: Text(t.watchAdUnlock24h),
      ),
    ),
  ),
```

### Strings necessárias (adicionar ao T / strings.dart)
```dart
String get watchAdUnlock24h => _('Assistir anúncio e liberar 24h',
    'Watch an ad to unlock 24h', 'Ver anuncio y desbloquear 24h');
String get proGranted24h => _('PRO liberado por 24h! Aproveite 🎉',
    'PRO unlocked for 24h! Enjoy 🎉', '¡PRO desbloqueado por 24h! Disfruta 🎉');
String get adLoading => _('Anúncio carregando, tente de novo em instantes.',
    'Ad loading, try again in a moment.',
    'Anuncio cargando, inténtalo de nuevo en un momento.');
```

---

## 7. IAP — Produto no_ads (lib/services/store_products.dart)

```dart
class StoreProducts {
  static StoreProduct get removeAds => StoreProduct(
    id: 'no_ads',
    kind: ProductKind.removeAds,
  );
  static List<StoreProduct> get all => [removeAds];
}
```

**Regra:** preço SEMPRE via `PurchaseService.instance.priceOf(id)` — NUNCA chumbar moeda/valor.

---

## 8. RatePrompt multi-janela (lib/services/rate_prompt.dart)

```dart
static const _windows = [3, 10, 25]; // ações positivas para disparar review

static Future<void> registerPositiveAction({BuildContext? context}) async {
  final prefs = await SharedPreferences.getInstance();
  final n = (prefs.getInt(_kCount) ?? 0) + 1;
  await prefs.setInt(_kCount, n);
  for (var i = 0; i < _windows.length; i++) {
    if (n >= _windows[i] && !(prefs.getBool(_doneKeys[i]) ?? false)) {
      await prefs.setBool(_doneKeys[i], true);
      // ... mostrar review
    }
  }
}
```

**IMPORTANTE:** usar `n >= _windows[i]` (NÃO `==`) — se o contador já passou do threshold
em sessão anterior, ele ainda dispara na próxima ação positiva.

Acionar em: salvar favorito, compartilhar mensagem, compartilhar imagem.

---

## 9. SCREENSHOT_MODE (builds de captura para Play Store)

Suprimir TODOS os anúncios numa build específica:

```dart
// Em cada widget/service de ads:
static const _screenshotMode = bool.fromEnvironment('SCREENSHOT_MODE');

// AdsService.init():
void init() {
  if (_screenshotMode || _initialized || !_supported) return;
  ...
}

// BannerPlaceholder.build():
if (_screenshotMode) return const SizedBox.shrink();

// NativeAdCard._load():
if (_screenshotMode || !(Platform.isAndroid || Platform.isIOS)) {
  _failed = true; return;
}
```

Build para screenshots:
```bash
flutter build apk --debug \
  --dart-define=SCREENSHOT_MODE=true \
  --dart-define=LANG_OVERRIDE=pt
```

---

## 10. AdMob Console — setup de mediação (usuário faz)

Para cada formato (Banner, Interstitial, Rewarded, App Open):
1. AdMob → Mediation → Criar grupo de mediação
2. Selecionar formato + Android
3. Adicionar redes: **Meta** (Facebook Audience Network), **Unity Ads**, **AppLovin MAX**
4. Cada rede requer cadastro gratuito separado + IDs de placement
5. Publicar grupo

Redes programáticas (Open Bidding — ativar todas):
- Xandr/AppNexus, StartApp, Appier — pagam bem para audiência BR/LATAM

---

## 11. Checklist final

- [ ] `_useTestAds = false`, todos os 5 IDs reais preenchidos
- [ ] App ID no AndroidManifest.xml
- [ ] AD_ID permission no manifesto
- [ ] Mediation adapters no build.gradle.kts (Meta + Unity + AppLovin)
- [ ] ProGuard rules adicionadas
- [ ] Rewarded em StoreScreen + card home
- [ ] RatePrompt com `n >= threshold` e 3 janelas `[3, 10, 25]`
- [ ] SCREENSHOT_MODE nos 3 widgets de ads (banner, native, AdsService)
- [ ] Produto `no_ads` em StoreProducts.all
- [ ] Preço via `PurchaseService.priceOf()` — sem R$ chumbado
- [ ] `packaging { jniLibs { useLegacyPackaging = false } }` em build.gradle.kts
- [ ] `android:extractNativeLibs="false"` no `<application>` do manifest
- [ ] `flutter analyze` limpo
- [ ] Build AAB assinado + ProGuard/R8 sem erros
- [ ] Versão bumpada (versionCode > anterior na Play)
