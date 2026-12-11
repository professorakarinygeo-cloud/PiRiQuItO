# Museu Piriquito 🏛️🐦

Aplicativo em React Native / Expo para Android e iPhone. Acervo inicial vazio: **nenhuma peça de exemplo é apresentada como se fosse autêntica**. Cadastre suas peças reais com título, categoria, descrição, procedência e foto.

## Executar

```sh
npm install
npx expo start
```

## APK

A workflow `.github/workflows/museu-android.yml` compila um APK de depuração instalável no GitHub Actions após mudanças na pasta `museu-piriquito/` na branch principal. Baixe o artefato `museu-piriquito-apk` na execução da workflow. Alternativamente, use `npx eas-cli build -p android --profile preview` (requer conta Expo).

## IPA

O projeto Expo é compatível com iOS, mas gerar um IPA instalável requer assinatura e provisioning Apple válidos. Para uma build com EAS: `npx eas-cli build -p ios --profile preview`; a distribuição real pode exigir Apple Developer Program. O GitHub Actions Android **não** produz um IPA.

## Dados e segurança

O cadastro fica **apenas no armazenamento local do aparelho**, sem servidor ou sincronização. Fotos escolhidas do dispositivo são gravadas no diretório privado do aplicativo. Não há login nem autorização remota: qualquer pessoa que tenha acesso ao aparelho e abra a aba Acervo pode editar o catálogo local. Não publique endereço residencial ou localização exata do museu. Para objetos arqueológicos, verifique o status de guarda/exposição com o IPHAN.
