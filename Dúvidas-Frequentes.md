
**`1. Precisa Instalar algo para o Bot funcionar?`**

**R:** Sim, o bot utiliza as bibliotecas do Phyton.
Acesse o Link: [https://youtu.be/L1CkRyTmpxM](https://youtu.be/L1CkRyTmpxM)
Nele mostra como realziar a Instalação e configuração.

**`2. Tenho que fazer alguma configuração para o Bot executar`**

**R:** Recomendo que seja configurado a quantidade de naves que voce tem e a quantidade que deseja enviar.
Para realizar essa configuração, edite no bloco de notas o arquivo "config.yaml".

Edite:

   **"qtd_spaceships"** com a quantidade de naves que você tem.

   **"qtd_send_spaceships"** com a quantidade de naves que você deseja enviar para lutar.

**`2. O Bot não executa nenhuma ação.`**

**R:** Abra o jogo na tela das naves, inicie o bot.
Deixe o jogo em 1º plano e acompanhe se ele vai clicar nas naves que estiverem com o botão **“Fight”** vermelho. 
Se ele não clicar, tente substituir a imagem “spg-go-fight.png” ![](https://github.com/sCryptoHelp/spacecrypto-bot/blob/main/targets/spg-go-fight.png?raw=true) localizada dentro da pasta “targets” e repita o teste.

Caso funcione será necessário _substituir as demais imagens_ que estão na pasta.

Caso mesmo assim não funcione, desinstale o Phyton e apague a pasta localizada no **“C:\Program Files\Python310”** e repita o processo de Instalação seguindo o passo a passo disponível nesse link: [https://youtu.be/L1CkRyTmpxM](https://youtu.be/L1CkRyTmpxM)

**`3. Como faço para limitar até qual Boss(Wave) o bot deve ir?`**

**R:** Acesse o arquivo config.yaml

- Mude o parâmetro “limit_wave: False” para “limit_wave: True“
- Informe no parâmetro ”qtd_limit_wave: “ o limite de qual Boss(Wave) o bot pode ir.
- Defina no parâmetro “type_limit_wave” o que o bot deve fazer quando chegar na Limitação das Wave. 
  No parametro type_limit_wave escolha entre as Opções:
    EndFight - Apenas renova as Naves
    Surrender - Apenas desiste da Luta
    EndFightAndSurrender - Renova as Naves e Desiste da Luta - Volta para o 1 Boss
Lembrando que essa função só é ativada com o parâmetro limit_wave: True

**`4. Consigo configurar para o Bot reiniciar o jogo de tempos em tempo?`**

**R:** Sim, acesse o arquivo config.yaml

Informe no parâmetro “time_restart_game:” o tempo desejado em minutos para o Bot reiniciar o Jogo.

**`5. Consigo configurar para o Bot só enviar as Naves FULL (Vida no maximo)?`**

**R:** Sim, acesse o arquivo config.yaml

Mode o parametro **"send_space_only_full"** para **True**

**`6. Consigo configurar para o Bot enviar para Luta(Wave) mesmo com time incompleto?`**

**R:** Sim, acesse o arquivo config.yaml

Mode o parametro **"send_incomplete_team"** para **True**

Informe no parametro **"send_space_min"** a quantidade minima de naves que o bot deve tentar selecionar.

Informe no parametro **"qtd_check_reloadSpacheship"** quantas vezes o bot vai tentar atigir o maximo de naves. Esse valor quando atingido, se o minimo de naves configurada no send_space_min ja estiver Ok o bot vai iniciar a Luta.