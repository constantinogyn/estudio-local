# Estúdio local

Estúdio de música em um único arquivo HTML. Abre no Chrome ou no Edge com dois cliques, sem instalar nada. As gravações ficam no computador.

![Tela do Estúdio local](docs/tela.png)

## Como usar

1. Baixe o arquivo [`estudio-local.html`](estudio-local.html): abra o link e use **Download raw file**.
2. Abra com o Chrome ou o Edge, em um computador.
3. Ative a pedaleira ou o microfone, ou abra uma música.

O passo a passo completo está na [documentação em PDF](docs/documentacao-estudio-local.pdf).

## O que ele faz

- Grava guitarra e voz, juntas ou separadas, cada uma na sua faixa.
- Mede e corrige o atraso da pedaleira e do microfone.
- Tem sons prontos: Voz limpa, Guitarra base e Guitarra solo.
- Muda a velocidade e o tom de forma independente.
- Tem afinador, leitura de acordes, metrônomo e repetição de trecho.
- Divide, corta, move, repete e desfaz.
- Separa uma música em até 6 instrumentos, usando a placa de vídeo.
- Busca sons e arquivos MIDI com licença aberta.
- Guarda os projetos no navegador e exporta em arquivo.
- Explica cada controle ao passar o mouse.

## Internet e privacidade

As gravações não são enviadas para lugar nenhum. A internet só é usada para buscar sons e para baixar o separador (57 MB) no primeiro uso.

## Situação

Versão 5. Testado no Chromium com entradas de áudio simuladas. Ainda faltam testes com pedaleira, microfone e bateria eletrônica reais.

## Continuar o projeto

[`docs/prompt-continuar-estudio-local.md`](docs/prompt-continuar-estudio-local.md) traz um pedido pronto para uma IA que programe, com a arquitetura, as regras e os testes.

## Licença

O código do Estúdio local usa a [licença MIT](LICENSE): você pode usar, modificar e distribuir, mantendo o aviso de autoria.

As peças de terceiros têm licenças próprias, listadas em [`licencas/LEIA-ME.md`](licencas/LEIA-ME.md).
