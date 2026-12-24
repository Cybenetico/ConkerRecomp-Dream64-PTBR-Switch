# Teste de compatibilidade — Dream64 PT-BR no ConkerRecomp

## Objetivo
Registrar os resultados relatados ao executar a versão Dream64 Brazilian Portuguese Uncensored v1.0.1 de Conker's Bad Fur Day no ConkerRecomp para Nintendo Switch.

## Resultados relatados
- O jogo iniciou no Nintendo Switch.
- A tradução para português brasileiro funcionou.
- O conteúdo sem censura foi mantido.
- As texturas HD foram preservadas e posteriormente reativadas.
- O enquadramento 16:9 ainda apresenta cortes nas bordas e permanece como problema em aberto.

## Adaptação de compatibilidade
Segundo o relato do teste, a alteração foi feita diretamente no executável NRO do ConkerRecomp, em código ARM64, ajustando o valor de identificação/hash esperado pela verificação da ROM para reconhecer a versão Dream64.

A ROM traduzida não foi alterada para remover a verificação. A adaptação descrita é uma modificação binária pontual no NRO, não uma recompilação integral do jogo.

Os offsets, bytes de instrução e valores internos exatos do patch ainda precisam ser confirmados por comparação binária dos arquivos original e modificado. Por isso, não são especificados aqui.

## Arquivos e hashes registrados
| Arquivo | SHA-256 |
|---|---|
| ROM original USA Rev 0 | `32e6a8b970ec12ac5f782344945aa0c98a193832eefb687529d03bab6948714b` |
| ROM Dream64 PT-BR Uncensored | `9b579c372d5500076f7848c33cc11ad375990b755115ab7269aa5bd02d0f8c7c` |
| NRO adaptado informado no teste | `ee90d71e1833e7cb9b64b48741cfd7e6dc4b9f303cb0973afc0eab44f8102f26` |

Esses valores foram registrados durante a conversa e devem ser recalculados nos arquivos locais antes de qualquer reprodução independente.

## Texturas
O pacote de texturas HD é separado, no formato `.rtz`; ele não está embutido na ROM.

## Limites e distribuição
Este repositório documenta pesquisa de compatibilidade não oficial. Não distribui ROM, jogo, assets protegidos por direitos autorais ou pacote de texturas. Use somente arquivos obtidos legalmente.

## Próximos testes
- Registrar a versão/commit exato do ConkerRecomp.
- Registrar firmware e modelo do Switch.
- Recalcular os hashes dos arquivos usados.
- Investigar separadamente o corte de imagem em 16:9.
- Confirmar offsets e instruções antes de publicar um patch reproduzível.
