# Mayvin Machine para PS5

Launcher experimental para baixar, preparar e abrir seus jogos Steam em um PS5 com jailbreak, usando Wine/Prospero Win. Use somente jogos que você possui.

## Download e instalação

Baixe o app, o kit compatível e o guia na [página de releases](https://github.com/alexsandrojuniorpv/mayvin-machine-ps5/releases).

- `Mayvin-Machine-PS5.zip`: aplicativo e serviço Steam sem dados de conta.
- `Mayvin-Runtime-Kit.zip`: ambiente de execução compatível.
- `LEIA-ME.txt`: requisitos, instalação, login e atualização.
- `Mayvin-Sources.zip`: fontes, dependências incluídas e revisões.
- `SHA256SUMS.txt`: conferência dos arquivos.

Base testada: PS5 Fat, firmware 13.60, com jailbreak ativo, ShadowMountPlus e carregador ELF local na porta 9021. Extraia no PC e use as ferramentas de cópia indicadas no guia para preservar permissões. Reserve pelo menos 6 GB, além dos jogos. Não use modo de repouso com jailbreak.

## Nesta versão

- Um jogo preparado pode abrir pela Home do PS5, iniciando e aguardando a Steam quando necessário.
- O Mayvin procura versões ao abrir e avisa por notificação nativa. A instalação é manual, em Configurações > Atualizações.
- Cópia da versão anterior para restauração; dados de conta preservados ao trocar o serviço.
- Conta Steam separada por perfil PS5. Abra o Mayvin e prepare os jogos ao selecionar outro perfil.
- Conquistas por notificação, integração com saves na nuvem e interface em pt-BR ou inglês conforme o idioma do console.
- Correção da preparação de executáveis grandes, que afetava a instalação do Coral Island.

Não há garantia de compatibilidade com todos os jogos. DRM, anti-cheat, áudio, desempenho e estabilidade variam. Esta entrega ainda precisa da aceitação de uma instalação limpa completa em outro console.

A primeira release deste canal usa **0.8.0**, o mesmo número da base anterior. Ela precisa ser instalada conforme o guia; não será oferecida como versão maior a uma instalação antiga também numerada 0.8.0. Versões seguintes usarão este repositório como canal de atualização.

## Apoie o desenvolvimento

Contribuições voluntárias ajudam nos testes de jogos, nas correções e na manutenção do Mayvin.

- Brasil, via PixGG — https://pixgg.com/mayvin
- Apoio internacional, via Ko-fi / PayPal — https://ko-fi.com/mayvin

No console, use a câmera do celular para abrir a página pelo QR e escolher o valor. Em pt-BR, o aviso mostra o PixGG. Nos demais idiomas, mostra o Ko-fi. A aba Donate oferece as duas opções. O aviso aparece na primeira abertura após reiniciar o console e depois a cada três aberturas.

## Fontes, créditos e permissões

Derivado do [Playden](https://github.com/leolobato/playden), com componentes de Prospero Win, Wine e outros projetos. Consulte `LICENSE` e `THIRD_PARTY_NOTICES.md` no aplicativo e nas fontes para os créditos e licenças de cada componente.

O repositório principal é mantido pelo proprietário: outras pessoas não recebem permissão para alterar seus arquivos diretamente. Isso não modifica os direitos de cópia e modificação concedidos pelas licenças dos componentes, incluindo GPL-3.0-or-later.
