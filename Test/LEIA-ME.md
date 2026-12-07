# Minhas Finanças — como gerar o APK

App de controle de **entradas e saídas**: saldo do mês, lançamentos, categorias,
repetição mensal (contas fixas e parcelas), relatório com gráficos, exportar CSV e backup.
Funciona **offline** e guarda os dados no próprio aparelho.

## Caminho 1 — Mais rápido (sem programar): PWABuilder

1. Hospede a pasta `www/` em qualquer lugar com HTTPS (GitHub Pages, Netlify, Firebase Hosting — todos têm plano grátis).
2. Acesse **https://www.pwabuilder.com**, cole o endereço do app e clique em **Package for stores → Android**.
3. Baixe o pacote, que já vem com o **APK** (para instalar direto) e o AAB (para a Play Store).

> Só quer testar? Abra o endereço no Chrome do celular → menu ⋮ → **Instalar app**.
> Fica igual a um app, com ícone na tela inicial.

## Caminho 2 — APK com Capacitor (Android Studio)

Requisitos: Node 20+, Android Studio (já traz o SDK e o Java).

```bash
npm install
npx cap add android          # cria a pasta android/
npm run icons                # gera os ícones a partir de assets/
npx cap sync android
npx cap open android         # abre no Android Studio
```

No Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
O arquivo sai em `android/app/build/outputs/apk/debug/app-debug.apk`.

Pelo terminal, sem abrir o Android Studio:

```bash
cd android
./gradlew assembleDebug      # no Windows: gradlew.bat assembleDebug
```

### APK assinado (para publicar)
**Build → Generate Signed Bundle / APK** e siga o assistente.

## Mudou algo em `www/`?
Rode `npx cap sync android` e gere o APK de novo.

## Onde ficam os dados?
No armazenamento local do app (localStorage). Desinstalar o app apaga os dados —
use **Ajustes → Salvar backup** antes.
