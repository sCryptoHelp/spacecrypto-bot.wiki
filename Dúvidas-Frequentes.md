
**`1. Precisa Instalar algo para o Bot funcionar?`**

[R: Sim, Leia-mais...](https://github.com/sCryptoHelp/spacecrypto-bot/wiki/1.-Precisa-Instalar-algo-para-o-Bot-funcionar%3F)

**`2. Tenho que fazer alguma configuração para o Bot executar`**

[R: Sim, Leia-mais...](https://github.com/sCryptoHelp/spacecrypto-bot/wiki/2.-Tenho-que-fazer-alguma-configura%C3%A7%C3%A3o-para-o-Bot-executar)

**`2. O Bot não executa nenhuma ação.`**

[R: Abra o jogo na tela das naves, Leia-mais...](https://github.com/sCryptoHelp/spacecrypto-bot/wiki/2.-O-Bot-n%C3%A3o-executa-nenhuma-a%C3%A7%C3%A3o.)

**`3. Como faço para limitar até qual Boss(Wave) o bot deve ir?`**

[R: Acesse o arquivo, Leia-mais...](https://github.com/sCryptoHelp/spacecrypto-bot/wiki/3.-Como-fa%C3%A7o-para-limitar-at%C3%A9-qual-Boss(Wave)-o-bot-deve-ir%3F)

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