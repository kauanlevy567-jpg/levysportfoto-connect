# LevySportFoto Connect

Repositório público para **distribuição das atualizações** do aplicativo macOS LevySportFoto Connect.

> **Estado atual:** estrutura inicial de distribuição. **Ainda não há uma atualização online publicada ou validada.** O aplicativo 2.3 atualmente permite atualização local por arquivo `Connect.swift`; o mecanismo de atualização online ainda precisará ser implementado e testado no macOS.

## Objetivo

Manter **um único aplicativo** instalado no Mac. As futuras versões devem ser obtidas pelo menu **Atualizações** do próprio Connect, preservando os dados do usuário.

## Modelo proposto

- Código-fonte completo e dados dos fotógrafos **não devem** ser publicados neste repositório público.
- Cada versão estável será distribuída por uma [GitHub Release](../../releases), com pacote macOS e notas da versão.
- O cliente verificará a versão, baixará o pacote por HTTPS, **validará sua assinatura de código e integridade**, efetuará backup do aplicativo e da fila e instalará a nova versão após encerrar o processo.
- A atualização deve manter o mesmo identificador e caminho do aplicativo existente.
- A fila local permanece em `~/Library/Application Support/LevySportFoto Connect/queue.json`; nenhuma atualização deve apagar ou sobrescrever dados do usuário.
- Se a verificação, compilação ou substituição falhar, a versão anterior deve permanecer utilizável.

## Situação das integrações

A Fotto informou que **não oferece API para integração de outros sistemas** atualmente. O painel web integrado e a entrega assistida de fotografias dependem de testes e da autorização da plataforma. Não há confirmação de upload automático nem sincronização de eventos pela API.

## Próximos marcos

1. Implementar no aplicativo o cliente de atualização online que consulte a última Release.
2. Preparar compilação e assinatura de código para macOS Apple Silicon.
3. Publicar uma Release de teste, com checksum e assinatura verificáveis.
4. Testar no Mac a instalação sobre o aplicativo existente, com preservação da fila e rollback.
5. Somente depois habilitar a atualização online como fluxo principal.

**Segurança:** não publique aqui senhas, cookies de sessão, tokens, fotos de clientes, `queue.json` ou dados privados.
