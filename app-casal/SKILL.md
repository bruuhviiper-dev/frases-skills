---
name: app-casal
description: >-
  Playbook para criar apps de CASAL/RELACIONAMENTO (contador de namoro "dias
  juntos" + widget na tela inicial) da Phantom Tecnologia para a Play Store.
  Estrutura NOVA (não é o template de frases). Invoque quando o usuário pedir
  "cria um app de casal", "contador de namoro", "dias juntos", "app de
  relacionamento" ou equivalente. Executa do scaffold à entrega com monetização
  DIVERSIFICADA (banner + rewarded 24h + IAP Premium único + packs de temas).
---

# App de Casal — Contador de Namoro (Phantom Tecnologia)

Nicho de altíssima busca no BR ("app de casal", "contador de namoro", "dias
juntos", "nosso amor"). Concorrentes: Love Days (só contador), Between (gringo,
exige conta), Cupla (agenda). NOSSA brecha: **PT nativo, sem cadastro, offline,
widget bonito + mensagens de amor prontas + grátis com IAP barato**.

Este é um app com **estrutura própria** (NÃO forkar o template de frases). Só
reaproveitar conveniências da família: keystore compartilhada, marca Phantom,
páginas de site, skill `aso-playstore`, e o padrão de notificação sincronizada
([[notificacao-card-sync-frase-do-dia]]).

## Convenções da família (reusar)
- Pasta canônica `C:\Users\Particular\Desktop\appN`; próximo número livre.
- Keystore de upload compartilhada: `C:\Users\Particular\keystore\upload.jks`
  (alias `upload`). `android/key.properties` gitignored — copiar de outro app
  com `Copy-Item` SEM ler (tem senha). NUNCA commitar `key.properties`/`*.jks`.
- git só via **PowerShell** (bash dá "Permission denied"); push é do usuário
  (login GitHub). "NativeCommandError" no PowerShell é só stderr do git.
- Java p/ jarsigner: `C:\Java\jdk-17.0.19+10\bin`. Flutter: `C:\flutter\bin`.
- Marca: `AppInfo.developer='Phantom Tecnologia'`, cross-promo com os outros
  pacotes (calendário, horóscopo, frases em inglês, cantadas...).

## Arquitetura (telas)
1. **Onboarding** (1ª vez): nomes do casal + **data de início** (namoro) +
   (opcional) **foto do casal** (image_picker, fica local). Salvar em prefs.
2. **Início** — o coração: **contador grande** "X dias juntos" (e também
   meses/anos, horas), foto do casal ao fundo, **mensagem de amor do dia**
   (determinística por dia, offline — reusar conteúdo de frases de amor),
   botão **compartilhar card** (imagem "faz X dias 💞").
3. **Datas** — datas importantes do casal (1º beijo, aniversário, noivado,
   casamento...) com **contagem regressiva** + **notificação na véspera** (usar
   o padrão sincronizado: agendar N eventos individuais, reagendar na abertura;
   nada de texto congelado).
4. **Personalizar** — temas de cor, **molduras**, fontes do card (grátis +
   premium). É onde entram os desbloqueios.
5. **Mais** — ativar **widget**, remover anúncios (loja), avaliar, compartilhar
   o app, cross-promo Phantom.

## DIFERENCIAL técnico (a "estrutura nova")
- **Widget na tela inicial (Android AppWidget)** via pacote `home_widget`:
  mostra "X dias juntos" + nomes + foto. É o recurso que gruda o usuário e
  copia o forte do Love Days. Atualizar o widget no onboarding, ao abrir e 1×/dia.
- Contador em tempo real (dias/horas) + marcos ("100 dias!", "1 ano!") com
  celebração.

## Monetização DIVERSIFICADA (o pedido: "diversifique como vai ser pago")
Modelo grátis + camadas (entrega 100% automática via Google Play Billing — o
usuário paga e libera na hora, sem intervenção):
1. **Banner** AdMob adaptativo no rodapé (free).
2. **Rewarded (vídeo)** → libera **1 tema/moldura premium por 24h** OU o widget
   premium temporário. Opt-in, ao tocar num item bloqueado (`grantTemporaryPro`).
3. **IAP "Premium" (compra única, R$ 9,90)** → remove anúncios + **todos** os
   temas/molduras/widgets premium **pra sempre** (id `premium` ou reusar `no_ads`
   que também libera tudo).
4. **(opcional) Packs de temas** (não-consumível, R$ 2,90–4,90 cada) para quem
   não quer o Premium cheio — dá ticket menor e volume.
5. **(opcional futuro) Assinatura "Casal Premium"** mensal (backup na nuvem,
   temas novos todo mês). BR converte menos em assinatura — só depois de validar.
- ads_service: nascer com `_useTestAds=true` + placeholders `0000`; pedir os IDs
  reais (App ID + banner + rewarded) ao usuário antes do AAB de produção. App ID
  no manifesto. Declarar AD_ID no Play.

## Passos de execução (ordem)
1. **Scaffold**: `flutter create --org com.<nome> --project-name <proj> appN`
   (PowerShell). Definir nome da loja + pacote (permanente — confirmar com o
   usuário). Tema romântico (rosa/vermelho gradiente, corações, cards glass).
2. **Dependências** (pubspec): shared_preferences, provider, google_fonts,
   google_mobile_ads, in_app_purchase, flutter_local_notifications,
   flutter_timezone, timezone, image_picker, share_plus, url_launcher,
   **home_widget**, flutter_launcher_icons, flutter_native_splash.
3. **Estado** (AppState): nomes, dataInicio, fotoPath, tema, molduras,
   entitlements (premium), tempPro (rewarded 24h), reminderOn.
4. **Telas** na ordem acima. Contador com `Timer.periodic` ou cálculo no build.
5. **Widget** home_widget + layout XML nativo (AppWidgetProvider). Testar no
   device (arrastar o widget pra tela).
6. **Notificação** sincronizada (padrão do app34/horóscopo): agendar as datas do
   casal + "mensagem de amor do dia" no horário; reagendar na abertura.
7. **Ícone + splash** (coração/casal, rosa) via flutter_launcher_icons
   (PowerShell) — REMOVER o inset 16% em `mipmap-anydpi-v26/ic_launcher.xml`
   (trocar `<inset>` por `<foreground android:drawable=.../>`).
8. **Build APK** → instalar no device (`C:\Android\Sdk\platform-tools\adb.exe`) →
   testar onboarding, contador, datas, widget, compartilhar, loja.
9. **ASO**: INVOCAR a skill `aso-playstore` (título ≤30 / breve ≤80 / longa
   ≤4000) mirando "contador de namoro / app de casal / dias juntos / nosso amor".
10. **Produção**: IDs reais → `_useTestAds=false` → `flutter build appbundle
    --release` → verificar `jarsigner -verify` (jar verified) + App ID dentro do
    AAB → renomear `appN-<slug>-vX.Y.Z-FINAL.aab`.
11. **Screenshots**: adb + demo mode (barra limpa) + rede off (sem banner);
    compor chamativos (fundo rosa, headline + print). Ver gotchas abaixo.
12. **Site**: `bruuhviiper-dev/bruuhviiper-dev.github.io` → `apps/<slug>.html` +
    `privacidade-<slug>.html` + card no index + sitemap; commit/push (PowerShell).
13. **Entrega**: pasta `PUBLICAR_appN_<Nome>` com AAB + ícone 512 + prints +
    ASO.txt + LEIA-ME (pacote, categoria "Estilo de vida", idade 13+, política,
    produto `no_ads`/`premium` R$, nota da versão). Sempre a nota junto
    ([[entregar-aab-com-nota]]).
14. **Repo**: `git init` + `.gitignore` (key.properties/*.jks/build/) + commit +
    remote `bruuhviiper-dev/appN`; usuário cria o repo e faz o push.

## Gotchas
- **Play BR não vende app pago de entrada** → sempre grátis + IAP barato.
- **home_widget**: precisa do AppWidgetProvider nativo + `widget_layout.xml` em
  `android/app/src/main/res/layout` + registrar no Manifest; testar no device
  real (emulador às vezes não lista o widget).
- **image_picker**: pedir permissão; foto fica local (privacidade — declarar na
  política que não sobe pra servidor).
- **screencap com `>` no bash corrompe PNG** em alguns casos — usar
  `adb exec-out screencap -p > x.png` funciona aqui; se vier 0 bytes o device
  bloqueou (pedir p/ desbloquear).
- **flutter_launcher_icons re-adiciona inset 16%** no ic_launcher.xml — remover.
- **Notificação**: NUNCA usar `matchDateTimeComponents.time` com texto fixo
  (congela). Agendar dias/eventos individuais e reagendar na abertura.

## Entregáveis finais (checklist)
AAB produção assinado • ícone 512 • 4+ screenshots chamativos • ASO
(título/breve/longa/nota) • página + política no site • produto IAP criado no
Console • repo no GitHub • pasta `PUBLICAR_appN_<Nome>` com LEIA-ME.
