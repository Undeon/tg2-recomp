
# 🏎️ Top Gear 2 Recomp

**A native Windows reimplementation of Top Gear 2.**

Uma reimplementação nativa de Top Gear 2, desenvolvida para Windows x64 com .NET 10 Native AOT. Sem necessidade de emulador externo, sem telemetria e sem conexão com a internet.

O objetivo é reproduzir a experiência original do clássico de SNES, preservando sua jogabilidade e aprimorando sua apresentação visual com recursos modernos.

> **BYOR — Bring Your Own ROM:** nenhuma ROM ou conteúdo protegido por direitos autorais é distribuído com este projeto.

[Download](https://github.com/Undeon/tg2-recomp/releases/latest) · [Reportar um problema](https://github.com/Undeon/tg2-recomp/issues) · [Changelog](CHANGELOG.md)

---

## ✨ Destaques

- **Reimplementação nativa:** executável Windows x64 compilado com .NET 10 Native AOT.
- **Sem emulador externo:** execução independente, sem precisar configurar um emulador de SNES.
- **Widescreen nativo:** suporte a apresentação 16:9 sem simplesmente esticar a imagem original.
- **Modo CRT:** opções de proporção 4:3 e molduras CRT.
- **Integer Scaling:** escalonamento inteiro para preservar a nitidez dos pixels.
- **Save States:** dez slots para salvar e carregar o progresso durante o jogo.
- **Multiplayer:** suporte aos modos de corrida para um ou dois jogadores.
- **Idiomas:** inglês e português brasileiro.
- **Gratuito:** sem anúncios, telemetria ou conexão com servidores externos.

## 📥 Download e instalação

Acesse a página de releases para baixar a versão mais recente:

**[⬇️ Baixar Top Gear 2 Recomp](https://github.com/Undeon/tg2-recomp/releases/latest)**

1. Baixe o arquivo `TopGear2-Recomp-win-x64.zip`.
2. Extraia o conteúdo para uma pasta de sua preferência.
3. Obtenha uma cópia legal da ROM original **Top Gear 2 (USA)**.
4. Coloque a ROM dentro da pasta `rom/` ou diretamente ao lado do executável.
5. Execute `Top Gear 2 Recomp.exe`.

Não é necessário instalar um emulador ou configurar um ambiente .NET separadamente para executar a versão publicada.

### ROM necessária

O programa requer uma ROM limpa, sem cabeçalho, correspondente à versão americana de Top Gear 2.

| Propriedade | Valor |
|---|---|
| Jogo | Top Gear 2 (USA) |
| Formatos | `.sfc` ou `.smc` |
| Tamanho | 1.048.576 bytes (1 MiB) |
| SHA-256 | `76B2702C4BE8B668C1017F2817C280283C275EAA41535BF6FFA8B2D2220B68C6` |
| SHA-1 | `8AC5DAB79B319DEB525DE73F9A51877DF7A7ED9F` |
| CRC32 | `2B88BEE8` |

O nome do arquivo da ROM não importa, desde que tenha a extensão `.sfc` ou `.smc` e corresponda à imagem esperada.

**Importante:** o projeto não fornece, hospeda ou distribui ROMs. O usuário é responsável por obter e utilizar sua própria cópia legal.

## 🎮 Recursos e funcionalidades

### Opções avançadas de vídeo

A versão 0.2.0 introduziu o submenu **ADVANCED OPTIONS**, disponível em inglês e português brasileiro.

As opções incluem:

| Opção | Descrição |
|---|---|
| Fullscreen | Executa o jogo em tela cheia. |
| CRT 4:3 | Apresentação com proporção clássica. |
| Widescreen 16:9 | Apresentação em formato widescreen nativo. |
| Integer Scaling | Escalonamento inteiro da imagem. |
| Integer Overscale | Opção de escalonamento ampliado. |
| CRT Bezels | Molduras CRT ao redor da imagem. |

As opções incompatíveis são gerenciadas automaticamente para evitar combinações conflitantes. As preferências são salvas automaticamente.

### Widescreen nativo

O suporte a 16:9 vai além da ampliação da imagem.

Diversas telas foram adaptadas para a resolução interna de 400 × 224 pixels, preservando a proporção e evitando distorções.

Entre as telas contempladas estão:

- Menus e configurações.
- Seleção e introdução das pistas.
- Telas de senha e continuação.
- Resultados das corridas.
- Telas de qualificação.
- Corridas para um ou dois jogadores.

Também foram adicionados elementos gráficos em 4K, incluindo molduras e fundos adaptados aos diferentes formatos de apresentação.

### Save States

O sistema de save states permite salvar e restaurar o estado da corrida sem depender exclusivamente do sistema original de progresso.

São disponibilizados dez slots.

| Tecla | Função |
|---|---|
| `F1` | Salvar no slot selecionado. |
| `F2` | Selecionar o slot anterior. |
| `F3` | Selecionar o próximo slot. |
| `F4` | Carregar o slot selecionado. |

Os estados incluem informações de progresso da corrida, situação de pausa ou chegada e estado do áudio.

O sistema também possui notificações visuais para operações de salvamento e carregamento, além de tratamento para arquivos antigos ou incompatíveis.

### Física e fidelidade ao original

A reimplementação busca reproduzir o comportamento do Top Gear 2 original, incluindo detalhes da simulação.

Entre os aprimoramentos estão:

- Cálculo de direção baseado na velocidade real da simulação.
- Reprodução mais fiel da força centrífuga nas curvas.
- Correções na resposta do volante e no estado de derrapagem.
- Ajustes de atrito em zebras, grama, terra, areia e neve.
- Correção da ordem de processamento das colisões nas bordas da pista.
- Partículas animadas de poeira, grama e terra geradas pelas rodas traseiras.
- Fumaça dos pneus nas zebras com comportamento compatível com o jogo original.

## 🌎 Idiomas

O projeto disponibiliza os seguintes idiomas:

- English (`en-US`)
- Português brasileiro (`pt-BR`)

O idioma pode ser configurado pelo arquivo `TopGear2.cfg`:

```ini
Language=pt-BR
```

Traduções adicionais da comunidade são bem-vindas por meio de Pull Requests na pasta `assets/texts/`.

## ⚙️ Configuração

O arquivo `TopGear2.cfg` permite personalizar as configurações do jogo.

As principais seções incluem:

- `[P1]`: configurações e mapeamento de teclas do jogador 1.
- `[P2]`: configurações e mapeamento de teclas do jogador 2.
- `[Game]`: preferências gerais do jogo.

As opções de apresentação também podem ser ajustadas diretamente pelo menu ADVANCED OPTIONS.

Recomenda-se fechar o jogo antes de editar manualmente o arquivo de configuração.

## 🔒 Segurança e integridade

O projeto não utiliza telemetria e não precisa de conexão com a internet para funcionar.

As versões publicadas disponibilizam hashes SHA-256 para verificação da integridade dos arquivos.

### Verificação da versão 0.2.0

| Arquivo | Tamanho | SHA-256 |
|---|---:|---|
| `Top Gear 2 Recomp.exe` | 2,57 MB | `FEC4D6F5228DE5A4C0B2D5DCA4AED226E6C644106222AEB25EAA0AA7C1CCD874` |
| `assets.pak` | 11,65 MB | `D158178DE7DA7F549AFB72C8E677C392745DD084E8AD61C787A3BCF06D648153` |
| `TopGear2-Recomp-win-x64.zip` | 13,69 MB | `60F6ECD1E8029F404D27E5061076951C7A197D051F179AF8551DFC134C702A46` |

**Verificação no VirusTotal:** [Consultar VirusTotal](https://www.virustotal.com/)

O Windows SmartScreen pode exibir um aviso na primeira execução. Isso pode acontecer com executáveis que não possuem uma assinatura de reputação reconhecida pelo Windows.

Sempre baixe os arquivos pelos canais oficiais e confira seus hashes antes de executar.

## 🤝 Contribuições

Embora o código-fonte da reimplementação seja privado, contribuições relacionadas à documentação, traduções e relatos de problemas são bem-vindas.

Você pode contribuir através de:

- [Issues](https://github.com/Undeon/tg2-recomp/issues): reporte bugs e sugira melhorias.
- [Pull Requests](https://github.com/Undeon/tg2-recomp/pulls): contribua com traduções e documentação.
- [Patreon](https://www.patreon.com/): apoie o desenvolvimento e participe das discussões sobre futuras melhorias.

## 📌 Sobre o projeto

Top Gear 2 Recomp é um projeto independente de reimplementação de um clássico dos jogos de corrida.

O projeto não é afiliado, patrocinado ou endossado pela Nintendo, Kemco ou pelos detentores dos direitos de Top Gear 2.

O código-fonte da reimplementação é fechado para evitar reutilização não autorizada do trabalho desenvolvido.

O jogo é e continuará sendo gratuito.

**Obrigado por apoiar o projeto e manter vivo o legado de Top Gear 2!** 🏁
