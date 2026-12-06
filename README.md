# Catálogo de Imóveis — João Pessoa

Dashboard com **47 empreendimentos de 7 construtoras** (Nordeste, Alliance, Delta,
Setai GP, DRX, ADR e Neo), com busca, filtros, fotos, detalhes e botão de WhatsApp.

Arquivo principal: **index.html** (tudo em um só arquivo — não precisa instalar nada).

---

## 1. Como abrir

Dê **duplo clique** em `index.html`. Ele abre no navegador (Chrome, Edge, etc.).

## 2. Personalizar (nome, marca, WhatsApp, CRECI)

1. Abra o `index.html` com o **Bloco de Notas** (clique direito → Abrir com → Bloco de Notas).
2. Procure a palavra **CONFIG** (fica no começo do `<script>`, perto do fim do arquivo).
3. Edite estes campos:

```js
const CONFIG = {
  broker: "Elton Batista",               // seu nome
  brand: "Elton Batista Imóveis",        // nome da sua marca
  creci: "CRECI-PB 14349",               // seu CRECI
  whatsapp: "5583999748431",             // SÓ NÚMEROS com 55 + DDD + número
  photo: "foto-corretor.jpg",            // foto de perfil
  instagram: "https://www.instagram.com/eltonbatistaimoveis/"
};
```

**Foto de perfil:** para trocar, basta substituir o arquivo `foto-corretor.jpg`
na pasta `catalogo-imoveis` por outra foto com o mesmo nome. A foto aparece no
topo e no rodapé do catálogo. Use preferencialmente uma foto quadrada e de boa luz.

4. Salve e recarregue a página (F5).

> ⚠️ O WhatsApp **precisa** estar no formato: `55` + `83` + número (só dígitos).
> Exemplo: `5583998771122`. Sem espaços, traços ou parênteses.

## 3. Publicar grátis e mandar o link pro cliente

O jeito mais fácil: **Netlify Drop**.

1. Acesse **https://app.netlify.com/drop**
2. Arraste a **pasta inteira** `catalogo-imoveis` para a página.
3. Em segundos você recebe um link tipo `https://seunome.netlify.app`.
   (Crie a conta gratuita para manter o site no ar e renomear o link.)
4. Mande esse link no WhatsApp para os clientes.

Alternativa: GitHub Pages, Vercel, Cloudflare Pages — todos com plano grátis.
Publicar é necessário para o botão **“Copiar link deste imóvel”** funcionar
(links de arquivo local não abrem no celular do cliente).

## 4. Mandar UM imóvel específico pro cliente

1. Abra o imóvel no catálogo.
2. Clique em **“Copiar link deste imóvel”**.
3. Cole no WhatsApp — o link termina em `#nome-do-imovel` e abre direto nele.

## 4.1 Apresentação em tela cheia

Ao abrir um imóvel, clique na **foto** ou no ícone **⛶** (canto superior esquerdo da
imagem) para abrir a apresentação. Navegue com as setas **‹ ›**, as miniaturas no
rodapé, o teclado (**← →**) ou **deslizando o dedo** no celular. **Esc** ou **✕** fecham.

## 4.2 Ícone na tela inicial do celular

O ícone do atalho usa a sua **foto de perfil** (`foto-corretor.jpg`), através de
`icon-180.png` (iPhone/iPad), `icon-48.png` (favicon) e `manifest.json` +
`icon-192.png`/`icon-512.png` (Android). O nome exibido é **Elton Imóveis**.

Se o atalho antigo mostrava a letra "C", **remova e adicione de novo** — o celular
guarda o ícone do momento em que o atalho foi criado:

- **iPhone/iPad:** toque e segure o ícone → *Remover da Tela de Início* → abra o link
  no Safari → Compartilhar → **Adicionar à Tela de Início**
- **Android:** toque e segure o ícone → *Remover* → abra o link no Chrome → menu **⋮** →
  **Adicionar à tela inicial**

Para trocar a foto do ícone, substitua `foto-corretor.jpg` e os arquivos `icon-*.png`
pelas novas versões (ou peça que eu gere).

## 5. Tabela de valores (Drive)

Nos imóveis que têm material no Google Drive, o card mostra o selo dourado
**“Tabela de valores”** e, ao abrir o imóvel, a faixa **“Tabela de valores atualizada —
toque para abrir aqui”** exibe o PDF oficial da construtora **dentro do próprio
dashboard** (ex.: *“TABELA DE PREÇOS DO MARALL PARK – DEZEMBRO DE 2026”*), com botão
extra “Abrir tabela no Drive”.

Imóveis com tabela hoje (13): Nexus One, Mares Blanc, Mares Bessa, Mares Seaside,
Mares Seaview, Mares Cabo Branco, Leme by Neo, Blanc by Neo, Marall Park, Sand Park,
Park Arbory, Park H2Orizon e Ocean Art Park.

Para os demais, o modal mostra **“Solicitar tabela de valores”**, que abre o WhatsApp
com a mensagem pronta pedindo a tabela daquele imóvel (Nordeste, Alliance, Delta e
Setai não divulgam tabelas abertamente — se você tiver os PDFs, é só enviar que eu
embuto igual).

Para atualizar: no `<script>`, procure o campo `tabela:` dentro do imóvel e cole o
link do novo arquivo (`https://drive.google.com/file/d/ID/view`). As pastas do Drive
precisam continuar públicas.

## 6. Atualizar dados, fotos e preços

No `<script>`, procure **DATA**. Cada imóvel é um bloco assim:

```js
{
  n: "Enseada",                        // nome
  c: "Nordeste Incorporações",         // construtora
  b: "Jardim Oceania",                 // bairro
  t: "Apartamento",                    // tipo
  m: "20–180 m²",                      // metragem
  q: "3 a 4 suítes",                   // quartos/suítes (opcional)
  st: "lanc",                          // pre: pré-lançamento | lanc: lançamento
                                       // obras: em obras | pronto: pronto
                                       // "" = não exibir etiqueta
  d: "Descrição curta do imóvel.",
  imgs: ["https://.../foto1.jpg", "https://.../foto2.jpg"],
  link: "https://...",                 // página oficial (opcional)
  drive: "https://drive.google.com/..." // pasta do Drive (opcional)
}
```

- **Preço:** os sites das construtoras não publicam valores — todos aparecem como
  “Sob consulta”. Para mostrar valores, adicione o campo `preco: "R$ 480.000"` e me
  avise que ajusto o código para exibi-lo.
- **Fotos locais (importante):** as **262 fotos dos 47 imóveis** agora ficam dentro
  da pasta `imagens/` (otimizadas em 1400px, ~45 MB no total). O catálogo não depende
  mais dos sites das construtoras nem do Google Drive para exibir fotos — nada fica
  “sumido” por bloqueio ou lentidão de terceiros. Para trocar uma foto, substitua o
  arquivo correspondente ou edite o campo `imgs`.
- **Todos os 47 imóveis têm foto.** As do Reef Park e Hyde Park vieram das galerias
  da base digital (portal parceiro), já que a pasta oficial do Hyde estava privada.
  Se você conseguir o material oficial da DRX, podemos trocar.
- **Drive:** os botões "Mais fotos (Drive)" e as tabelas continuam apontando para as
  pastas do Drive — elas precisam seguir compartilhadas como "Qualquer pessoa com o link".

## 7. Avisos importantes

- As **fotos são carregadas dos sites das construtoras** (links diretos). Se uma
  construtora trocar o site, alguma foto pode deixar de carregar — é fácil substituir.
- Os **dados (metragens, status)** foram extraídos dos sites oficiais em dezembro/2026.
  Confirme disponibilidade e condições com a incorporadora antes de negociar.
- O rodapé já traz o aviso de que as imagens são ilustrativas e os valores sob consulta.
- **Fotos de fundo:** vista aérea e orla de Tambaú por Marcos Elias de Oliveira Júnior
  (CC0); praias do Bessa por MTur Destinos (domínio público) e da Penha por A. Júnior
  (CC BY 2.0); Farol do Cabo Branco por Pbendito (CC BY-SA 2.5) — via Wikimedia Commons.
  Arquivos: `joao-pessoa.jpg`, `tambau.jpg`, `bessa.jpg`, `penha.jpg`, `farol.jpg` —
  podem ser trocados mantendo o mesmo nome. Essas 5 fotos também formam o **fundo
  contínuo do catálogo**: um slideshow fixo que troca a cada 9 segundos, atrás dos
  cards, cobrindo toda a rolagem sem nenhum espaço vazio.
