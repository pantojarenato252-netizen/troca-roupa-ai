TROCA ROUPA AI — PACOTE COM GERAÇÃO REAL

O que já está pronto:
- Interface para selecionar a foto da pessoa.
- Foto da roupa OU descrição por texto.
- Envio para a API de virtual try-on.
- Mostra o resultado e permite salvar a imagem.
- A chave da API fica no servidor (.env), nunca no HTML.

IMPORTANTE SOBRE O GRATUITO:
A API documenta um plano BASIC grátis de 100 requisições por mês (não 5 ou 10 por dia). Isso dá uma média de cerca de 3 por dia. O limite pode mudar e a plataforma pode aplicar limites adicionais. Não prometemos 5–10 por dia.

PARA ATIVAR:
1. Um responsável deve ajudar a criar/gerenciar a conta RapidAPI, se necessário.
2. Abra https://rapidapi.com/texelmoda-texelmoda-apis/api/try-on-diffusion e confira o plano BASIC gratuito e seus limites atuais.
3. Copie a chave da API.
4. Instale Node.js 18 ou superior no computador/servidor.
5. Nesta pasta, copie .env.example para .env e substitua COLE_SUA_CHAVE_AQUI pela chave real.
6. No terminal, rode: npm install
7. Depois: npm start
8. Abra http://localhost:3000

PARA USAR NO CELULAR:
O servidor precisa ficar publicado em um serviço HTTPS. Não coloque a chave da API no arquivo HTML nem envie a chave em conversa. Depois de hospedar, o endereço HTTPS do servidor pode ser instalado na tela inicial do Android pelo menu do navegador.

API:
A integração usa POST https://try-on-diffusion.p.rapidapi.com/try-on-file, enviando avatar_image e clothing_image ou clothing_prompt. Resposta de sucesso é uma imagem JPEG.

Privacidade:
As fotos selecionadas são enviadas ao provedor da API para processamento. Não use fotos de outras pessoas sem autorização. Confira os termos e a política do provedor antes de usar.
