# Readest — Modo narrador pt-BR

Fork do [readest/readest](https://github.com/readest/readest) com narração
em português do Brasil como padrão. Licença **AGPL-3.0** (ver `LICENSE`),
créditos ao projeto original Readest preservados.

## O que muda

- **Português por padrão:** quando o livro não declara idioma, o idioma é
  detectado pelo conteúdo do texto; o fallback final é `pt-BR` (antes era `en`).
- **Voz padrão pt-BR:** `pt-BR-FranciscaNeural` (fallback `pt-BR-AntonioNeural`).
- **Velocidade padrão:** `1.3x` → `1.0x` (modo narrador).
- **Pausas de narrador:** frase `0,15s` → `0,35s`; parágrafo `0,30s` → `0,60s`;
  SSML com `<break>` após vírgula (200 ms), ponto/`?`/`!` (450 ms) e `;`/`:` (250 ms).
- **Números** lidos como cardinais (`<say-as interpret-as="cardinal">`).
- **pt-BR e pt-PT não colidem mais:** a preferência guarda o código completo.

## Arquivos alterados (base: commit 873c057)

- `apps/readest-app/src/app/reader/hooks/useTTSControl.ts`
- `apps/readest-app/src/services/constants.ts`
- `apps/readest-app/src/services/tts/TTSUtils.ts`
- `apps/readest-app/src/services/tts/gap.ts`
- `apps/readest-app/src/services/tts/providers/edge.ts`
- `apps/readest-app/src/utils/ssml.ts`

Patch aplicado (gerado pelo git a partir do diff):
`workspace/your_files/Readest-Narrador-ptBR-aplicado.patch`

Verificação local: typecheck 0 erros, lint (Biome) nos 6 arquivos OK,
testes SSML 56/56, `pnpm build` (web) OK.

## Compilar o APK Android

Actions → **Build Android Narrador pt-BR (APK debug)** → Run workflow.
O artefato `Readest-Narrador-ptBR-Android-arm64-debug` contém o APK debug
(arm64, assinado com a chave debug — instalável no celular sem keystore
de release). Workflow: `.github/workflows/build-android-narrador.yml`.

## Testar a voz

Livro pt-BR sem idioma declarado → voz Francisca, 1.0x, pausas após
vírgula/ponto. Livro em inglês → voz inglesa, sem regressão. Trocar
pt-BR/pt-PT não deve sobrescrever a preferência.
