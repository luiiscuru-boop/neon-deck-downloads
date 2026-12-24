# Neon Deck para Windows

Personalize sua tela USB de 320 × 480 com indicadores do PC, imagens, GIFs e mensagens de descanso.

## [Baixar NeonDeck.exe · Windows x64](https://github.com/luiiscuru-boop/neon-deck-downloads/releases/download/v0.11.0/NeonDeck.exe)

**Versão portátil 0.11.0 em teste.** Basta baixar e abrir. O aplicativo inclui as bibliotecas, a ajuda e os avisos de terceiros. Pressione **F1** para consultar o guia.

[Baixar ZIP com guia e licenças](https://github.com/luiiscuru-boop/neon-deck-downloads/releases/download/v0.11.0/NeonDeck-0.11.0-win-x64.zip) · [Avisos de terceiros](AVISOS.txt)

### Primeiros passos

1. Feche outros aplicativos que controlam a telinha. Conecte uma tela compatível com um cabo USB de dados.
2. Abra **NeonDeck.exe** e aguarde a conexão automática. Sem dispositivo, use a prévia local.
3. Arraste os indicadores e edite as cores e fontes. Em **Modo descanso**, escolha uma animação ou importe um GIF.
4. Mantenha o aplicativo aberto. Para levar seu tema a outro computador, use **Salvar tema** e **Abrir tema**.

### Compatibilidade

- Windows 10 ou 11 x64 com .NET Framework 4.8 ou 4.8.1.
- Tela USB serial XuanFang Rev. B de 320 × 480 com ID `1A86:5722`. Uma tela por vez. Outras revisões e monitores HDMI não são compatíveis com este envio USB.
- Uso e temperatura da GPU dependem de uma GPU NVIDIA compatível. A temperatura da CPU pode exigir privilégios de administrador e suporte do sensor. Um traço significa leitura indisponível.
- A última configuração fica em `%LOCALAPPDATA%\NeonDeck-v2.xml`. Os temas exportados incluem a mensagem e os arquivos de mídia selecionados.

### Integridade dos arquivos

Esta versão não possui assinatura digital. O Windows pode exibir um aviso. Mantenha as proteções ativas. Para comparar o SHA-256, abra o PowerShell na pasta de download e execute `Get-FileHash .\NeonDeck.exe`.

| Arquivo | SHA-256 |
| --- | --- |
| NeonDeck.exe | `a59576e32917f081720b6315294761be9dfc6616b1abe20f62da97dbf76ee742` |
| NeonDeck-0.11.0-win-x64.zip | `6296a588b8e792d3fde5c85dcc3c490bd691cb410793fc438321e33df3aa7de9` |
