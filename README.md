# 🐦 Piriquito Draw AI

**Protótipo de IA de desenho sem APIs e sem modelos pré-treinados.** Abre no navegador, funciona offline depois de baixar os arquivos.

## O que faz
- Você desenha com o mouse ou com o dedo, dá uma etiqueta e salva exemplos.
- A memória fica no armazenamento local do navegador (localStorage).
- A geração escolhe exemplos por etiqueta, reamostra os traços, interpola os exemplos e aplica variações suaves, exibindo cada traço na tela.
- Exporta/importa memória JSON e salva PNG.

## Limitações honestas
Esta primeira versão **não é uma rede neural** nem entende linguagem natural. Ela aprende exemplos rotulados e recombina os traços; não aprende a desenhar objetos nunca vistos. Para criar uma rede neural do zero, será necessário implementar e treinar um modelo generativo, criar uma representação dos desenhos e obter muito mais dados.

## Executar
Abra `index.html` num navegador moderno, ou publique o repositório com GitHub Pages. Nenhuma API, biblioteca externa ou conta é necessária.

## Segurança e privacidade
Os dados de treino permanecem no aparelho, não são enviados para servidores. Importe apenas JSON de origem confiável. Exporte backups periodicamente.