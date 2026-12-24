# ConkerRecomp — Dream64 PT-BR (Nintendo Switch)

Adaptação comunitária de compatibilidade para executar a edição **Dream64 PT-BR sem censura v1.0.1** no ConkerRecomp / CBFD-NX para Nintendo Switch.

## Status do projeto

- **Teste funcional:** o responsável pelo projeto confirmou que o jogo iniciou no Nintendo Switch e apresentou os textos em português brasileiro.
- **Compatibilidade:** o NRO foi direcionado ao identificador/hash exato da ROM Dream64 PT-BR sem censura v1.0.1.
- **Texturas HD:** o pacote pode precisar ser reativado nas opções de Mods após a substituição do NRO.
- **Widescreen:** foi relatado corte nas bordas em 16:9; esse ponto não foi corrigido por esta adaptação.

## Arquivo NRO — identificação

Nome: `ConkerRecomp_Dream64_PTBR.nro`  
Tamanho: **20.014.574 bytes**  
SHA-256: `38e4627d0b2f1e9049feb028ace24c03acdb011f4ecebbf75c3f11d938ed3ff6`

> **Aviso de distribuição:** o binário NRO ainda não está anexado a uma GitHub Release. Esta página documenta a versão validada; não use um arquivo de nome semelhante sem conferir o SHA-256 acima.

## ROM compatível

Esta adaptação foi preparada especificamente para a imagem **Dream64 PT-BR sem censura v1.0.1**.

SHA-256 da ROM:  
`9b579c372d5500076f7848c33cc11ad375990b755115ab7269aa5bd02d0f8c7c`

O repositório não distribui a ROM do jogo nem imagens completas de jogos. Cada usuário deve possuir sua própria cópia e obter/aplicar a tradução de forma legítima. Não presuma compatibilidade com outras revisões ou ROMs modificadas.

## Instalação

1. Faça backup do NRO original.
2. Coloque sua própria ROM compatível em `SD:/switch/ConkerRecomp/conker.z64`.
3. Copie o NRO compatível para `SD:/switch/ConkerRecomp/` e renomeie-o para `ConkerRecomp.nro`.
4. Inicie o Homebrew e execute ConkerRecomp.
5. Se necessário, reative o pacote de texturas HD nas opções de Mods.

Para retornar à configuração original, restaure o NRO original e utilize a ROM correspondente.

## O que foi alterado

A verificação integral da ROM foi mantida. A constante de hash esperada no NRO foi ajustada para o hash específico da edição Dream64 PT-BR sem censura v1.0.1. A comparação e o desvio de rejeição foram preservados; a adaptação não remove a validação nem aceita ROMs arbitrárias.

## Créditos e direitos

Conker's Bad Fur Day e seus elementos pertencem aos respectivos titulares. ConkerRecomp / CBFD-NX pertence aos seus autores e colaboradores. A tradução Dream64 pertence aos seus respectivos autores. Esta página documenta uma adaptação comunitária de compatibilidade e não reivindica propriedade sobre essas obras. Consulte as licenças e avisos dos projetos originais antes de redistribuir código ou binários derivados.
