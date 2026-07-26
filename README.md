# Fénix S

Extensão de browser que dá uma nova cara ao [Fénix](https://fenix.tecnico.ulisboa.pt/) do Técnico, sem tocar no conteúdo das páginas. Todo o conteúdo original mantém-se intacto, só a "moldura" à volta (sidebar, topo e rodapé) é substituída.

> ⚠️ Todo o código foi gerado por LLMs (Claude Sonnet 5). Usa por tua conta e risco e reporta bugs nas Issues.

## O que faz

- **Modo dark/light**, com o tema a ser guardado nas preferências do browser.
- **Sidebar colapsável** com acesso rápido às páginas mais usadas do Fénix.
- **Mapa do Fénix** no rodapé, para navegar rapidamente entre as várias secções do portal.
- **Interface unificada**: o mesmo aspeto visual aplica-se à generalidade das páginas do portal e das páginas de cadeiras, em vez de cada uma ter o seu próprio estilo (muitas vezes datado).

## Instalação

### Chrome / Edge / Brave (e outros baseados em Chromium)

1. Faz download ou clone deste repositório.
2. Abre `chrome://extensions`.
3. Ativa o **"Modo de programador"** (canto superior direito).
4. Clica em **"Carregar expandida"** e seleciona a pasta do repositório.
5. Pronto — entra no Fénix e a nova interface deve aparecer automaticamente.

### Firefox

1. Faz download ou clone deste repositório.
2. Abre `about:debugging#/runtime/this-firefox`.
3. Clica em **"Carregar extensão temporária"** e seleciona o ficheiro `manifest.json` dentro da pasta do repositório.
4. Pronto — entra no Fénix e a nova interface deve aparecer automaticamente.

> Nota: no Firefox esta instalação é **temporária** (desaparece ao fechar o browser), a não ser que a extensão seja instalada a partir de um `.xpi` assinado pela Mozilla.

## Aviso

Isto não é um produto oficial do Técnico/Fénix. É uma extensão de terceiros que altera apenas a aparência local no teu browser.
