# Padrão dos roteiros GPS Euro Tours

Todos os roteiros seguem este padrão (modelo: `torre-loriga-piodao`).

## Alfinete no mapa
- Ao tocar num alfinete (ponto ou zona) abre uma janela pequena com: **nome**, **foto** e botão **"Mais detalhes"** (PT/EN/ES/FR).
- O botão abre o texto completo e a galeria de fotos por baixo do mapa.
- Se o ponto não tem foto, a janela mostra só o nome e o botão.
- No código: função `criarPopup(o)` e `.bindPopup(()=>criarPopup(x))` nos marcadores.

## Fotos
- Cada ponto e cada zona tem `img: ["images/nome.jpg"]` (a primeira é a da janela do alfinete).
- JPG, até 800 px de largura, qualidade ~78, nomes sem espaços nem acentos, na pasta `images/` do roteiro.
- Se a foto faltar, o app esconde-a sem dar erro.

## Textos
- 4 idiomas (pt, en, es, fr) em todos os pontos e zonas.
- 3 a 5 frases, parafraseadas (sem copiar de outros sites).

## Coordenadas e raios
- Coordenadas confirmadas no Google Maps pelo Levy; `VERIFICAR-COORDENADAS.md` indica o estado (✅ 🟡 🔴).
- Raio 30-60 m em pontos isolados e 8-25 m em pontos muito próximos (o app escolhe o mais próximo).

## Ficheiros e publicação
- Pasta própria com `index.html`, `manifest.json`, `service-worker.js`, `pontos-tour.json`, `VERIFICAR-COORDENADAS.md`, `images/`.
- Subir o número `VERSAO` do `service-worker.js` a cada alteração.
- Cartão no menu da raiz (`index.html`) e na página /roteiros do site.
- Senha diária: `EURO-AAAAMMDD`.
