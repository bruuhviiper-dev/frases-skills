---
name: aso-utility-global
description: >-
  ASO completo para apps utilitários Android no mercado global (Tier 1/2, inglês primeiro).
  Gera: título/breve/longa/notas de versão + localizações (en-US/GB/AU/CA, es-419/ES, pt-PT,
  de-DE, fr-FR, nl-NL, it-IT, pl-PL, sv-SE) + pipeline de screenshots (Roborazzi/Paparazzi) +
  launch checklist. Tom: profissional, sem emojis na UI, sem concorrentes citados por nome.
  Invocar quando: "ASO", "ficha da loja", "screenshots", "lançamento" para app utilitário global
  da linha Forgeline ou qualquer utilitário em inglês. NÃO usar para apps de frases em PT-BR
  (ver skill aso-playstore).
---

# ASO Utility App — Padrão Global (Tier 1 / Tier 2)

Referência canônica: **ScanForge** (`C:\Users\Particular\Desktop\forgeline-scanforge\docs\ASO.md`).
Nenhum texto placeholder nas entregas — tudo preenchido e contado antes de entregar.

---

## 1. Pesquisa de keywords (obrigatório antes de escrever)

Buscar variações reais no Google / Play Console Growth:
- `"{tema} app"`, `"best {tema} app android"`, `"offline {tema}"`, `"free {tema} scanner"`, `"private {tema}"`
- Verificar sugestões do Play Console Search Terms (após lançamento)
- **NUNCA citar nomes de concorrentes** (CamScanner, Adobe Scan, etc.) — viola política da Play

Keywords alvo ScanForge (referência de densidade):
`document scanner`, `pdf scanner`, `scan to pdf`, `scanner app`, `ocr`, `text scanner`,
`image to text`, `receipt scanner`, `pdf maker`, `offline scanner`, `private scanner`,
`sign pdf`, `compress pdf`, `merge pdf`, `pdf editor`

Para outros apps: substituir pelo tema do app mantendo a mesma estrutura (genérico + canal + privacidade).

---

## 2. Título (≤ 30 caracteres)

Padrão da linha: `{AppName}: {Keyword} & {Keyword2}`

| App | Título |
|-----|--------|
| ScanForge | `ScanForge: PDF Scanner & OCR` |
| PDFForge | `PDFForge: PDF Editor & Reader` |
| FileForge | `FileForge: File Manager & Vault` |
| SignForge | `SignForge: Sign & Edit PDFs` |

Regras:
- Primeira keyword = categoria principal (máximo de buscas)
- Segunda keyword = diferencial ou sub-categoria
- Sem ponto final, sem emoji
- Contar caracteres com script antes de entregar

---

## 3. Descrição breve (≤ 80 caracteres)

Estrutura: `{Verbo de ação} {objeto} {canal}. {Diferencial}, {privacidade}.`

Exemplo ScanForge: `Scan documents to PDF offline. OCR, sign & compress, private with no cloud.`
(72 caracteres — verificado)

Regras:
- Keyword principal na primeira frase
- Mencionar "offline" ou "no cloud" se aplicável (diferencial)
- Verificar contagem EXATA antes de entregar

---

## 4. Descrição longa (≤ 4000 caracteres) — estrutura padrão

```
[GANCHO 2 linhas]
{Keyword principal} that works 100% offline. {Diferencial de privacidade}.
{Proposta de valor secundária}.

[BLOCO: WHY {APPNAME}]
✓ {Diferencial 1}
✓ {Diferencial 2}
✓ {Diferencial 3}
✓ {Diferencial 4}

[BLOCO: FEATURES] — subdivisão por categoria, keyword em CAPS por seção
▸ {CATEGORIA 1}
{Descrição natural com keywords distribuídas}

▸ {CATEGORIA 2}
{idem}

[BLOCO: {APPNAME} PRO — assinatura]
Upgrade to {AppName} Pro for the full experience:
• {Benefício Pro 1}
• {Benefício Pro 2}
• {Benefício Pro 3}
• {Benefício Pro 4}

Try free for 7 days. {Preço anual} per year after trial. Cancel anytime in Google Play.
Subscriptions auto-renew unless cancelled 24h before renewal. See Terms and Privacy Policy.

[BLOCO: PERFECT FOR]
Receipts, contracts, invoices, tax documents, forms, ID documents, homework, notes.

[FECHAMENTO]
Part of Forgeline — offline tools that respect your privacy.
```

Regras:
- Keyword principal aparece 2–4× de forma natural (sem stuffing)
- Usar `✓` ou `▸` para listas (Play renderiza bem)
- Disclosure de assinatura OBRIGATÓRIO na descrição longa (exigência da Play)
- Sem números de downloads inventados, sem "best" sem evidência
- Verificar comprimento total antes de entregar

---

## 5. Localizações — idiomas obrigatórios

| Locale Play | Idioma | UI screenshots | Termos locais chave |
|-------------|--------|----------------|---------------------|
| en-US | Inglês US | inglês | "Letter size", "organize", "color" |
| en-GB | Inglês UK | inglês | "A4 size", "organise", "colour" |
| en-AU | Inglês AU | inglês | igual en-GB |
| en-CA | Inglês CA | inglês | misto US/GB |
| es-419 | Espanhol LATAM | espanhol | "escáner de documentos", "digitalizar" |
| es-ES | Espanhol ES | espanhol | mesmos termos, ortografia ES |
| pt-PT | Português PT | português | "digitalizar documentos", "leitor de PDF" |
| de-DE | Alemão | inglês (só legenda traduzida) | "Dokumentenscanner", "Texterkennung", "PDF-Scanner" |
| fr-FR | Francês | inglês | "scanner de documents", "reconnaissance de texte", "numériser" |
| nl-NL | Holandês | inglês | "documentscanner", "OCR", "PDF scanner" |
| it-IT | Italiano | inglês | "scanner documenti", "OCR", "scanner PDF" |
| pl-PL | Polonês | inglês | "skaner dokumentów", "OCR", "PDF skaner" |
| sv-SE | Sueco | inglês | "dokumentskanner", "OCR", "PDF-skanner" |

Validar limites por script antes de entregar:
```bash
# Exemplo de validação
len=$(wc -m < title.txt); [ $len -le 30 ] || echo "ERRO: título $len chars"
```

---

## 6. Notas de versão (≤ 500 caracteres por locale)

Tom: curto, ativo, profissional. Focar em 2–3 melhorias principais. Sem "bug fixes" genérico.

Exemplo v1.0.0 en-US:
```
Introducing ScanForge! Scan documents to PDF with real-time edge detection, OCR on-device,
and PDF tools — all offline. No account required. 7-day free trial of Pro available.
```

---

## 7. Screenshots — pipeline de geração

### 7.1 Especificações
- Dimensões: **1080 × 1920** (portrait, 9:16)
- Fundo: cor da marca em gradiente sutil (ScanForge: `#2563EB` → `#1E40AF`)
- Frame: celular genérico desenhado em código (sem marca de fabricante)
- Legenda: Inter Bold, branco, topo da imagem (traduzida por locale)
- Dados fake realistas em inglês: "Lease Agreement", "Invoice #1042", "W-9 Form", "Receipt – Blue Bottle Coffee"

### 7.2 Ordem padrão (8 screenshots mínimo)
1. Tela de câmera com detecção de bordas ativa
2. Antes/depois de filtro — resultado "crystal clear"
3. OCR com texto destacado → "Extract text offline"
4. Busca encontrando palavra dentro de documentos
5. Ferramentas de PDF (merge/split/compress)
6. Assinatura sendo posicionada no PDF
7. Tela "Private by design — No account. No cloud. No tracking."
8. Biblioteca com pastas organizadas

### 7.3 Como gerar (Roborazzi/Paparazzi)
```kotlin
// marketing/src/test/kotlin/ScreenshotTests.kt
@RunWith(RobolectricTestRunner::class)
@Config(sdk = [33])
class ScreenshotTests {
    @get:Rule val composeRule = createComposeRule()

    @Test
    fun screenshot_library_en() {
        composeRule.setContent {
            ScanForgeTheme {
                LibraryScreen(state = fakeLibraryState(locale = "en"))
            }
        }
        composeRule.onRoot().captureRoboImage("screenshots/en-US/phone/08_library.png")
    }
}
```

Task Gradle: `./gradlew :marketing:generateStoreAssets`
- Gera screenshots em todos os locales
- Valida dimensões (1080×1920)
- Valida comprimento dos textos de legenda
- Falha o build se qualquer limite for excedido

---

## 8. Outros assets

| Asset | Dimensão | Notas |
|-------|----------|-------|
| Ícone | 512 × 512 | PNG 32-bit, sem transparência |
| Feature graphic | 1024 × 500 | Fundo sólido da marca, texto em inglês |
| Adaptive icon foreground | Vetorial SVG/XML | Sobre fundo transparente |
| Monochrome icon | Vetorial SVG/XML | Preto/branco, Android 13+ |

---

## 9. Configuração da Play Console

**Categoria:** Productivity
**Tags:** "Document scanner", "PDF", "Productivity tools"
**Content rating:** Everyone
**Contém anúncios:** No (declarar explicitamente)
**Classificação etária:** Verificar com formulário da Play (utilitários costumam ser "Everyone")

**Países da distribuição (Tier 1 + Tier 2, sem Brasil):**
EUA, Canadá, Reino Unido, Alemanha, França, Austrália, Holanda, Suécia, Noruega, Suíça, Áustria,
Bélgica, Irlanda, Nova Zelândia, Dinamarca, Finlândia, México, Chile, Colômbia, Argentina, Polônia,
República Tcheca, Hungria, Romênia, Portugal, Espanha, Itália.

---

## 10. Launch checklist

```
[ ] Closed testing: 12+ testadores, 14 dias (obrigatório para acesso à produção)
[ ] Data safety: formulário preenchido e honesto (ver docs/DATA_SAFETY.md)
[ ] Política de privacidade hospedada (GitHub Pages) — URL no Console
[ ] Subscription products criados: weekly, monthly, annual + oferta trial-7d
[ ] Preços configurados por país (não usar preços automáticos da Play sem revisar)
[ ] Formulário de consentimento UMP configurado no AdMob (se usar ads)
[ ] targetSdk 36 confirmado no AAB
[ ] 16 KB page size: zipalign check ok
[ ] Nenhuma permissão desnecessária no merged manifest
[ ] Rollout inicial: 20% → monitorar crashes/ANRs → 100% após 24-48h
[ ] Store listing experiments: testar ícone alternativo + 1º screenshot
[ ] Responder reviews em 24-48h (EUA/UK têm maior impacto no algoritmo)
```
