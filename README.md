# Ancestral IA · Grupo Cajú · Saberes em histórias

Desenvolvido por **Christian Amarildo Amorim Morais**, com o Grupo Cajú, para o Workshop Amazônia 2026 (Alter do Chão, 8 a 11/12/2026), a pedido do prof. Marcos Seruffo (LIIS/UFPA).

- Site: https://lpo-liis.github.io/Ancestral-IA/
- Repositório: https://github.com/LPO-LIIS/Ancestral-IA (LIIS/LPO, UFPA)

A pessoa conta uma história falando, gravando (inclusive offline) ou digitando. A IA divide a história em 4, 6 ou 8 cenas com falas. A pessoa revisa cena, legenda e fala junto ao conhecedor, e a mesma história sai em quatro formatos:

1. **Quadrinhos** (PNG para baixar e compartilhar, texto copiável)
2. **History board** (cenas numeradas com tomada de câmera)
3. **Ficha para imprimir** (folha A4 com referências e contexto)
4. **Cena 3D interativa em WebGL** direto no navegador + **Dados JSON para 3D / WebGL** (Three.js, Unity WebGL, Gaussian Splatting)

O site também traz **6 histórias prontas ilustradas** (o relato do Grupo Cajú + 5 exemplos baseados em práticas amazônicas documentadas nos quatro eixos do saber, com quadro *"O que esta história ensina"*), funcionando 100% sem internet.

## Versão atual e arquivo da v1

- **`index.html` (versão atual):** incorpora a coleta de campo (9 fotos da aldeia + 8 módulos de descrição com pergunta falada e escrita, áudio, foto/vídeo e cadastro item a item), revisão com aprovação comunitária, **Desenho animado (`.webm`/`.mp4` + `.srt`)**, **História contada (áudio por cena + narração)**, **Quadrinhos PNG**, **History board**, **Ficha PDF** e **Cena 3D WebGL**.
- **`archive/v1.html`:** versão anterior mantida apenas arquivada para histórico.

Tudo fica em um arquivo: `index.html`. Não tem servidor, banco de dados nem build.

## Como abrir

- No computador: dê dois cliques em `index.html`. Para o microfone funcionar, o ideal é servir por http:
  ```
  cd Ancestral-IA
  python3 -m http.server 8080
  ```
  e abrir `http://localhost:8080` no Chrome.
- O microfone usa o reconhecimento de voz do navegador. Funciona no Chrome e no Edge (computador e Android). No Safari e no Firefox o botão some e a pessoa digita.

## Como colocar no ar

Qualquer hospedagem de arquivo estático serve, porque é um arquivo só.

1. Domínio do evento (code129): enviar `index.html` para uma pasta, por exemplo `aswamazonia.code129.com.br/tirinhas/`. Precisa ser https, senão o microfone não funciona.
2. Netlify Drop: arrastar a pasta em https://app.netlify.com/drop. Sai um link https na hora.
3. GitHub Pages: criar um repositório, subir `index.html` e ativar Pages em Settings > Pages.

## IA usada

Fica em "Configurações de IA", no fim do passo 1.

| Parte | Padrão (sem chave) | Com chave do Gemini |
|---|---|---|
| Roteiro (dividir em quadros) | Pollinations (texto, gratuito) | Gemini (modelo `gemini-2.5-flash`, editável) |
| Imagens | Pollinations (`flux`, gratuito, sem cadastro) | Gemini (modelo `gemini-2.5-flash-image`, editável) |

- Se a IA de texto não responder, o site divide a história por frases e avisa. A pessoa revisa os quadros e segue normalmente.
- O Pollinations sem cadastro aceita 1 imagem a cada 45 segundos por IP (limite conferido em 08/12/2026). O site faz fila, mostra a contagem e espera sozinho quando o serviço pede. Uma tirinha de 4 quadros leva cerca de 3 minutos.
- Atenção no evento: todo mundo no mesmo Wi-Fi divide o mesmo IP, então duas pessoas gerando ao mesmo tempo dobram a espera. Para várias pessoas, use a chave do Gemini.
- A chave do Gemini é criada em https://aistudio.google.com/apikey. Ela fica salva só no navegador de quem digitou (localStorage). Em computador compartilhado, use o botão "Apagar chave deste navegador" ao sair. Para publicar com chave, restrinja a chave no Google Cloud ao domínio do site (restrição de referenciador HTTP).
- Os nomes dos modelos mudam com o tempo. Se o Gemini der erro de modelo, troque o nome no campo.

## Cuidados com a história

- Antes de gerar, a pessoa marca que a história é dela ou que tem autorização de quem contou.
- O site não guarda histórias nem imagens. O que fica salvo no navegador é só o nome do grupo, a logo, o idioma e as configurações.
- O roteiro passa por revisão humana antes do desenho. As instruções da IA pedem para manter nomes, lugares e falas de quem contou e para não inventar detalhes culturais (roupa, pintura, cocar, ritual) que a história não cita.
- Modelos de imagem ainda repetem estereótipos. Cada quadro tem botão "Refazer", e a cena de cada quadro pode ser reescrita na revisão.

## Personalizar

- Nome e logo do grupo: preencher no topo da página (ficam lembrados no aparelho).
- Textos fixos e traduções: objeto `T` no começo do `<script>` (chaves `pt` e `en`).
- Estilos de desenho: objeto `STY`.
- Regras de respeito enviadas à IA: constante `RULES`.
- Cores: variáveis `--uru` (urucum), `--rio` (verde-rio) e `--ink` no `:root`.

## Checklist para o dia

- [ ] Abrir o link em https no celular que vai ser usado e testar o microfone.
- [ ] Pôr nome e logo do grupo.
- [ ] Rodar "Usar exemplo" até o fim, incluindo "Baixar PNG".
- [ ] Se a internet do local for fraca, ter uma tirinha pronta baixada como reserva.
- [ ] Se for usar Gemini, testar a chave antes.

## Limites conhecidos

- Sem internet nada funciona, porque a IA roda fora.
- O Pollinations gratuito pode ficar lento ou colocar marca d'água em horário de pico. Com a chave do Gemini isso não acontece.
- O personagem pode mudar de aparência entre quadros. O campo "Personagens e lugar" e a semente fixa ajudam, mas não garantem.

## Equipe

- Christian Amarildo Amorim Morais: desenvolvimento do protótipo e documentação
- Marcos Seruffo: tecnologia do protótipo
- Marcos Lima: histórias reais
- Raffaella Moreira: saídas de acordo com cada comunidade
- Lais Sarlo: design e plataforma acessível
- Charlie Hackforth: diálogo com dados ecológicos
- Katie Lois: métodos de validação
