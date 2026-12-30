# Regras permanentes do projeto Félix (Vinci Automação)

## Nomes e pronúncia — inegociável
Chamar alguém pelo nome errado é ofensa. Vale para todos os Félix (GEM, FULL, V, app, WhatsApp, avatar; o PRO acabou em 09/11/2026 e virou FULL), para os textos e para quem trabalha neste projeto.

- **Félix**: a marca se escreve **Felyx** (F-E-L-Y-X) nas telas, nos botões e no código, e se fala sempre **Félix**, como o nome em português. Nunca "Felics", "Felis" nem soletrado.
- **Vinci** (a empresa, Vinci Automação, e Leonardo da Vinci): sempre em italiano, **Víntchi**. Nunca "Vince", "Vínsi" nem "Vinssi". Quando o Leandro fala "vinte" ou "20" sobre a empresa, ele quer dizer Vinci.
- **Respostas ao Leandro**: no texto escreva **Félix** e **Vinci**. **Víntchi** é só a pronúncia: vai nas instruções de voz (Gemini, TTS, avatar), nunca no texto escrito.
- **Onde a regra está gravada**:
  - no prompt de cada página de voz (`felyx-vinci-site/{gem,full,v}.html` e `jarvis-leandro/app/index.html`);
  - na voz dos áudios do WhatsApp: o nó Gemini TTS troca Felyx por Félix e Vinci por Víntchi nos workflows "Felyx — WhatsApp" e "Felyx — mandar áudio".
  - Página ou fluxo novo que fale precisa ter a mesma regra.

## Casa 4D (ordem VINCI-CASA4D-2212, 26/12/2026)
- O padrão do bot 4D e da planta interativa está em `CASA-4D.md` do repositório `jarvis-leandro`. Ler antes de mexer na Casa 4D, na voz dela ou nas cenas da planta.
- Resumo: toda área tocável nas duas vistas abre o mesmo painel; um resolvedor só para texto e voz; sucesso só com leitura de retorno; simulação sempre identificada; nenhum aparelho inventado; cada casa com a própria planta.

## Outras regras
- Segurança (câmeras, fechaduras, maçanetas, alarmes): só com API oficial do fabricante. Biblioteca não oficial nunca, porque está em jogo o nome, a marca e a reputação do Leandro.
- Alerta de bebê ou de câmera: alarme alto e imagem da câmera na hora, sem conversa com o Félix.
- O rosto do Félix é só LiveAvatar. Nunca outro avatar que mexa a boca errado.
- Falha nunca vai para o cliente. O Félix ganha tempo ("deixa eu dar uma olhadinha aqui") e manda a falha em silêncio pelo canal interno (workflow "Felyx — falhas").
- A palavra "Alexa" não existe para o cliente: o sistema da casa se chama Vinci.
- Chaves e senhas ficam em arquivo ou nas credenciais do n8n, nunca na conversa.
