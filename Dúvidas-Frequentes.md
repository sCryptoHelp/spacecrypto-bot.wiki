
**`1. O Bot não executa nenhuma ação.`**

**R:** Abra o jogo na tela das naves, inicie o bot.
Deixe o jogo em 1º plano e acompanhe se ele vai clicar nas naves que estiverem com o botão **“Fight”** vermelho. 
Se ele não clicar, tente substituir a imagem “spg-go-fight.png” ![](https://github.com/sCryptoHelp/spacecrypto-bot/blob/main/targets/spg-go-fight.png?raw=true) localizada dentro da pasta “targets” e repita o teste.

Caso funcione será necessário _substituir as demais imagens_ que estão na pasta.

Caso mesmo assim não funcione, desinstale o Phyton e apague a pasta localizada no **“C:\Program Files\Python310”** e repita o processo de Instalação seguindo o passo a passo disponível nesse link: [https://youtu.be/L1CkRyTmpxM](https://youtu.be/L1CkRyTmpxM)

**`2. Como faço para limitar até qual Boss(Wave) o bot deve ir?`**

**R:** Acesse o arquivo config.yaml
- Mude o parâmetro “limit_wave: False” para “limit_wave: True“
- Informe no parâmetro ”qtd_limit_wave: “ o limite de qual Boss(Wave) o bot pode ir.
- Defina no parâmetro “type_limit_wave” o que o bot deve fazer quando chegar na Limitação das Wave. 
  No parametro type_limit_wave escolha entre as Opções:
    EndFight - Apenas renova as Naves
    Surrender - Apenas desiste da Luta
    EndFightAndSurrender - Renova as Naves e Desiste da Luta - Volta para o 1 Boss
Lembrando que essa função só é ativada com o parâmetro limit_wave: True

**`3. Consigo configurar para o Bot reiniciar o jogo de tempos em tempo?`**

**R:** Sim, acesse o arquivo config.yaml
Informe no parâmetro “time_restart_game:” o tempo desejado em minutos para o Bot reiniciar o Jogo.

