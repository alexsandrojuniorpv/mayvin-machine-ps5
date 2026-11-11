# Fontes desta entrega

`Mayvin-Sources.zip` contém o snapshot do app e dos submódulos, o código do serviço Steam, os arquivos C/headers gerados para a sessão de fábrica r8 e o módulo que inicia a Steam pela Home. O inventário interno registra os hashes das fontes. Não contém dados de login, saves, `.remote/` ou metadados Git. A chave privada fixa usada por um teste HTTP da base foi omitida; gere seus próprios certificados de teste para executar esse teste isolado.

Base do app: Playden `f698acf3be860e4852ac76091d2dd4746b30def0`. Os arquivos desta entrega incluem modificações posteriores. As revisões de dependências estão em `playden/dependencies.lock.json`; preserve também as licenças incluídas.

Para um checkout com os metadados Git exigidos pelas verificações de revisão, clone a base e seus submódulos nas revisões fixadas e aplique as fontes do snapshot sobre ele. O arquivo `.gitmodules` registra os endereços públicos. Consulte `playden/docs/building.md` para os requisitos completos. O kit é compilado em Linux x86-64.

## Aplicativo e testes

No checkout `playden`, com CMake, Ninja e as dependências de rede fixadas preparadas:

```sh
cmake --preset linux-host
cmake --build --preset linux-host
ctest --preset linux-host --output-on-failure
```

A entrega passou pelos 37 testes Linux. O preset Linux cobre o backend; a UI macOS usa o preset próprio da base. Testes e build não substituem aceitação no PS5.

O pacote PS5 foi gerado com LLVM 18.1.8 extraído de apt.llvm.org, SDK de payload v0.43 e as bibliotecas cujos hashes constam no lock. O auxiliar de reabertura próprio também deve ser compilado com esse ambiente: outra distribuição do LLVM pode produzir bytes diferentes, e o empacotamento recusa um auxiliar com hash diferente do pin. Não atualize o pin só para contornar a recusa.

O ambiente usado antes de chamar `scripts/build-homebrew-ps5.sh` foi:

```sh
llvm="$PWD/deps/llvm-18.1.8-apt"
export LD_LIBRARY_PATH="$llvm/usr/lib/x86_64-linux-gnu:$llvm/usr/lib/llvm-18/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export LLVM_CONFIG="$llvm/usr/lib/llvm-18/bin/llvm-config"
export PLAYDEN_PS5_LOCAL_ARCHIVES=1
# Os três payloads abaixo são os publicados pela base 0.8.0, com hashes verificados.
export PLAYDEN_LAPY_HELPER_ELF=/caminho/base-0.8.0/FAKE77031/lapy.elf
export PLAYDEN_LAPY_HELPER_MANIFEST=/caminho/base-0.8.0/FAKE77031/lapy-manifest.json
export PLAYDEN_TITLE_REMOVER_ELF=/caminho/base-0.8.0/FAKE77031/title-remover.elf
unset PLAYDEN_RELAUNCH_ELF
bash scripts/build-homebrew-ps5.sh
```

O script compila `tools/update-notify/main.c` e `tools/self-update-relaunch/main.c` e empacota o app em `build/homebrew-ps5/dist/FAKE77031`. O aviso usa um auxiliar separado porque título e payload têm permissões diferentes no PS5. A reabertura aguarda o `app0` desaparecer; pastas de sandbox vazias ou só com `data/preinst` podem permanecer depois da saída.

## Serviço e kit

`service/generated-r8` guarda as fontes geradas para os workers do serviço que acompanha o pacote. `service/generated-launchers` contém launch/login/stop dessa mesma sessão. O starter e as rotinas de certificados, idioma e retenção de login estão em `service/mayvin-service`. Os scripts do processo e da ponte gráfica também estão incluídos; os diretórios locais usados nesses scripts precisam ser adaptados ao ambiente de compilação.

O cliente Steam fornecido no pacote é um componente separado, com seus próprios termos; não contém conta ou jogos. A fábrica preservada tem SHA256 `1f6222279649c6ce91d3d5313ef4758f12268b39fd1fb97fa9a1fd0f6a047201`.

`kit/home/build-module.sh`, `pwserverlink.c`, `profile-guard.h` e `home-steam.h` são as fontes/receita do módulo Home. A receita referencia os artefatos da compilação Wine/Prospero Win correspondente; ajuste as raízes locais, mantendo as revisões do manifesto. `build-kit05.py --revision 6` descreve a derivação do kit06 a partir do kit04 já qualificado, alterando apenas o módulo e os inventários. Não é uma receita de bootstrap do Wine inteiro. As fontes/revisões de Wine, Mesa e demais componentes são identificadas no manifesto do kit e nas licenças.

## Identificação dos binários

- App: `bbacfb6ce2fad9c13494b0ecfb78fb23efa9f09c943bf62a0be0f1454f22ba6e`.
- Auxiliar de reabertura: `9df10bcc509865802d39ed2079d1606156c929aa61991c8308fb098d1aba362b`.
- Auxiliar de aviso: `bd05722c7d71ca4d11cce708ef0f06018c0a8d5ed86aa6fe1a46d35d4fe69210`.
- Manifesto do kit06: `6d785fb2446373743ba6d889034f53f7052b753c4bef47376b5bd1f39a215daa`.
- Módulo Home: `446c91e90c6b20863daf1941ec728060cc07884d32de31607f1412156f25eaa5`.

