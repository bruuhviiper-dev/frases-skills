---
name: android-subscription-billing
description: >-
  Padrão completo de assinaturas Android offline-first: Play Billing Library 8+/9+,
  EntitlementManager com cache offline (7 dias sem conexão), paywall sem dark patterns,
  trial de 7 dias, estados grace/hold, developer menu de debug e verificação local.
  Modelado no ScanForge (linha Forgeline). Reutilizável em QUALQUER app Android com assinatura.
  Invocar quando: "adicionar assinatura", "billing", "paywall", "EntitlementManager",
  "Play Billing", "trial" em app Android nativo (Kotlin/Compose).
---

# Android Subscription Billing — Padrão Offline-First

Fonte canônica: **`:core:billing`** do ScanForge (`C:\Users\Particular\Desktop\forgeline-scanforge`).
Copiar a implementação diretamente quando for outro app da linha Forgeline.
Para outros apps: usar como referência de padrão.

---

## 1. Dependências

```toml
# gradle/libs.versions.toml
[versions]
billing = "7.1.1"   # atualizar para a mais recente estável no momento (preferir 8.x ou 9.x)

[libraries]
billing-ktx = { module = "com.android.billingclient:billing-ktx", version.ref = "billing" }
```

> **Requisito Play (dez/2026):** Play Billing Library ≥ 8.x. Preferir 9.x se disponível estável.
> Verificar versão atual em https://developer.android.com/google/play/billing/release-notes

---

## 2. ProductIds (centralizado)

```kotlin
// :core:billing/ProductIds.kt
object ProductIds {
    // ScanForge — template, substituir o slug por app
    const val PRO_SUBSCRIPTION = "{slug}_pro"      // ex: "scanforge_pro"
    const val PRO_LIFETIME = "{slug}_pro_lifetime"  // ex: "scanforge_pro_lifetime"

    // Base plans (configurados no Play Console)
    const val PLAN_WEEKLY  = "weekly"   // P1W
    const val PLAN_MONTHLY = "monthly"  // P1M
    const val PLAN_ANNUAL  = "annual"   // P1Y

    // Ofertas
    const val OFFER_ANNUAL_TRIAL = "annual-trial-7d"  // trial 7d, só novos assinantes
}
```

---

## 3. FreeTierLimits (centralizado)

```kotlin
// :core:billing/FreeTierLimits.kt
object FreeTierLimits {
    // Ajustar por app — NUNCA espalhar esses números pelo código
    const val MAX_PAGES_PER_DOCUMENT = 5
    const val OCR_PAGES_PER_DAY = 3
    const val TRIAL_REMINDER_DAYS_BEFORE_END = 2
    const val PRO_GRACE_OFFLINE_DAYS = 7L  // dias sem conexão antes de downgrade
}
```

---

## 4. Entitlement

```kotlin
// :core:billing/Entitlement.kt
sealed class Entitlement {
    data object Free : Entitlement()
    data class Pro(
        val source: Source,
        val inGrace: Boolean = false,  // pagamento falhou mas dentro do grace period
        val inHold: Boolean = false,   // conta em espera por pagamento
    ) : Entitlement() {
        enum class Source { SUBSCRIPTION, LIFETIME }
    }
}
```

---

## 5. EntitlementManager — offline-first

```kotlin
// :core:billing/EntitlementManager.kt
class EntitlementManager @Inject constructor(
    private val billingClient: BillingClientWrapper,
    private val dataStore: DataStore<Preferences>,
    private val clock: Clock,
) {
    // StateFlow consumido pela UI e pelos feature modules
    val entitlement: StateFlow<Entitlement> = ...

    // Startup + onResume: valida com Play e atualiza cache
    suspend fun refreshEntitlement() {
        val purchases = billingClient.queryPurchases()   // SUBS + INAPP
        val newEntitlement = computeEntitlement(purchases)
        persistToDataStore(newEntitlement)
        // Acknowledge toda compra não acknowledged
        purchases.filter { !it.isAcknowledged }.forEach { acknowledge(it) }
    }

    // Offline: se Play não responder, usar cache por até 7 dias
    private fun resolveOffline(cached: CachedEntitlement): Entitlement {
        val daysSinceLast = clock.daysSince(cached.lastVerifiedAt)
        return if (cached.isPro && daysSinceLast <= FreeTierLimits.PRO_GRACE_OFFLINE_DAYS) {
            Entitlement.Pro(source = cached.source)
        } else {
            Entitlement.Free
        }
    }
}
```

**Regras do EntitlementManager:**
- Sempre `queryPurchasesAsync` no startup e no `onResume`
- Sempre `acknowledgePurchase` em até 3 dias (senão Play reembolsa automaticamente)
- Cache no DataStore: `isPro`, `source`, `purchaseToken` (hash), `lastVerifiedAt`
- Se Billing indisponível offline → usar cache por até `PRO_GRACE_OFFLINE_DAYS` dias
- Expor `StateFlow<Entitlement>` consumido via Hilt em toda a árvore de UI

---

## 6. BillingClientWrapper

```kotlin
// :core:billing/BillingClientWrapper.kt
class BillingClientWrapper @Inject constructor(@ApplicationContext context: Context) {

    private val client = BillingClient.newBuilder(context)
        .setListener(purchasesUpdatedListener)
        .enablePendingPurchases(
            PendingPurchasesParams.newBuilder().enableOneTimeProducts().build()
        )
        .build()

    // Conectar no Application com retry exponencial (1s, 2s, 4s... até 60s)
    fun connectWithRetry(scope: CoroutineScope) { ... }

    // Lançar o billing flow (chama a Play Sheet)
    suspend fun launchBillingFlow(
        activity: Activity,
        productDetails: ProductDetails,
        offerToken: String?,
    ): BillingResult

    // Consultar compras ativas
    suspend fun queryPurchases(): List<Purchase>

    // Consultar detalhes dos produtos (para exibir preços no paywall)
    suspend fun queryProductDetails(productIds: List<String>): List<ProductDetails>
}
```

---

## 7. Paywall — regras sem dark patterns

### Obrigatório na UI
- **X (fechar) visível desde o início** — sem delay, sem esconder atrás de outros elementos
- Nenhum timer fake, countdown ou urgência artificial
- Nenhum preço hardcoded — sempre `ProductDetails.formattedPrice`
- Disclosure no paywall E na descrição longa da Play:
  ```
  "{Annual price}/year after 7-day free trial. Renews automatically.
  Cancel anytime in Google Play. {Weekly price}/week without trial."
  ```

### Cálculo de "Save X%"
```kotlin
fun calculateSavingsPercent(weeklyMicros: Long, annualMicros: Long): Int {
    val weeklyAnnualized = weeklyMicros * 52
    return ((weeklyAnnualized - annualMicros).toDouble() / weeklyAnnualized * 100).toInt()
}
```

### Linha do tempo do trial
```
Today            Day 5            Day 7
  |─────────────────|──────────────|
  Full access    Reminder       Charged
  (WorkManager notification → POST_NOTIFICATIONS)
```

### Estado offline no paywall
```kotlin
if (!billingAvailable) {
    // Não bloquear! Mostrar estado elegante
    PaywallOfflineState(
        message = "Connect to the internet to start your trial.\nAll free features keep working offline."
    )
}
```

---

## 8. Estados de assinatura (tratar todos)

| Estado Play | Tratamento no app |
|------------|-------------------|
| `PURCHASED` | Entitlement.Pro |
| `PENDING` | Mostrar "Payment pending — please wait" |
| Grace period | Entitlement.Pro(inGrace=true) + banner "Fix payment in Google Play" |
| Account hold | Entitlement.Free + banner "Fix payment to restore Pro" (deep link para central de assinaturas) |
| `CANCELED` | Entitlement.Free após vencimento |

```kotlin
// Deep link para central de assinaturas da Play
val intent = Intent(Intent.ACTION_VIEW,
    "https://play.google.com/store/account/subscriptions".toUri())
```

---

## 9. Lembrete de trial (WorkManager)

```kotlin
// Agendar no momento da compra do trial
fun scheduleTrialReminderIfNeeded(purchaseTime: Long) {
    val endTime = purchaseTime + TimeUnit.DAYS.toMillis(7)
    val reminderTime = endTime - TimeUnit.DAYS.toMillis(FreeTierLimits.TRIAL_REMINDER_DAYS_BEFORE_END)
    val delay = reminderTime - System.currentTimeMillis()
    if (delay <= 0) return

    WorkManager.getInstance(context).enqueueUniqueWork(
        "trial_reminder",
        ExistingWorkPolicy.REPLACE,
        OneTimeWorkRequestBuilder<TrialReminderWorker>()
            .setInitialDelay(delay, TimeUnit.MILLISECONDS)
            .build()
    )
}
```

Pedir `POST_NOTIFICATIONS` apenas neste momento (contexto: "para te lembrar antes do fim do trial").

---

## 10. Developer menu (debug only)

```kotlin
// :app/src/debug/kotlin/.../DevMenuScreen.kt  — NÃO existe no release
@Composable
fun DevMenuScreen(entitlementManager: EntitlementManager) {
    Column {
        Button(onClick = { entitlementManager.forceEntitlement(Entitlement.Pro(...)) }) {
            Text("Force Pro")
        }
        Button(onClick = { entitlementManager.forceEntitlement(Entitlement.Free) }) {
            Text("Force Free")
        }
        Button(onClick = { counterRepository.resetAll() }) {
            Text("Reset Free Tier Counters")
        }
        Button(onClick = { onboardingPrefs.reset() }) {
            Text("Re-open Onboarding")
        }
    }
}
```

Acessar: 7 toques na versão do app nas Settings (debug build).
Este ecrã **não existe** no release (`src/debug/` não vai para produção).

---

## 11. Checklist de billing

```
[ ] Play Billing Library ≥ 8.x (preferir 9.x) no version catalog
[ ] Produtos criados na Play Console: {slug}_pro (weekly/monthly/annual + annual-trial-7d)
[ ] In-app lifetime (opcional): {slug}_pro_lifetime — lifetimeEnabled = false por padrão
[ ] Grace period 7 dias + account hold ativados no Console
[ ] acknowledge em até 3 dias após compra
[ ] queryPurchases no startup E no onResume
[ ] Cache no DataStore: isPro + source + lastVerifiedAt
[ ] Offline: usar cache por até 7 dias sem reconexão
[ ] Disclosure na descrição longa da Play (preço + renovação + cancelamento)
[ ] Nenhum preço hardcoded na UI
[ ] Lembrete de trial via WorkManager (POST_NOTIFICATIONS em contexto)
[ ] Developer menu de debug em src/debug/ (nunca no release)
[ ] FakeBillingClientWrapper em :core:testing para testes unitários
[ ] Teste: compra → Pro ativo → cancel → Free após vencimento
[ ] Teste: offline → Pro ativo pelo cache → 7 dias → downgrade para Free
```
