<p align="center">
  <img src="docs/app_icon.png" alt="PS4 Uart Read" width="120">
</p>

# PS4 Uart Read

Lê a UART de um **PS4 (Slim, Fat ou Pro)** por um conversor USB-TTL e, em vez de só mostrar o texto
do erro, mostra **ERRO DETECTADO** com a **foto da placa e o componente suspeito marcado em vermelho**.

> Para assistência técnica. Programa gratuito, para Windows, sem instalação. Código fechado: só o executável é distribuído.

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Baixar o programa (Windows)</b></a>
</p>

<p align="center">
  <img src="docs/tela.png" alt="Tela do PS4 Uart Read mostrando RAM bloco 2/3 com defeito" width="100%">
</p>

---

## Como usar

1. Com o PS4 desligado e o cabo de força ligado, ligue **GND, TX e RX** da placa a um conversor USB-TTL (3,3 V).
   O TX do conversor vai no RX do PS4 e o RX do conversor no TX do PS4.
2. Abra o **PS4 Uart Read**, escolha o **modelo** (Slim, Fat ou Pro) e a **porta COM**, e clique em **Conectar**.
3. Ligue o console. O texto da UART aparece no **Monitor UART**, à esquerda.
4. Quando o programa reconhece um erro, o painel **Diagnóstico** mostra o que é e **marca na placa** a peça suspeita.

O baud é detectado sozinho (começa em 115200). Ao confirmar um erro a leitura para e a imagem fica na tela
(dá para desligar no interruptor **Parar ao detectar erro**). A imagem tem zoom: roda do mouse, arrastar,
botões +/− e duplo clique para ajustar. **Salvar log** grava o texto lido.

## O que ele reconhece

| O que aparece na UART | O que o programa mostra |
|---|---|
| `DCT[x/y] is disabled` | **RAM**: o bloco com defeito marcado na placa (cada bloco = 2 chips) |
| `loadBios -8` | **RAM, SYSCON ou NOR**: lista as peças a conferir |
| loop de `SAMU` | **APU** |
| `timer_mtk0` e depois silêncio | **Cristal** (aviso rápido em 3 s, confirmado em 10 s) |
| `eap key not available` | **NOR** corrompida |
| UART em branco por 15 s | **NOR** sem a flag de UART |
| boot normal | aviso verde **"Iniciou sem erros"** |

### Exemplo: RAM com defeito

O erro `DCT[2/3] is disabled` aponta o bloco de RAM 2/3 e a APU, lado a lado, nas duas faces da placa:

<p align="center">
  <img src="docs/placa_ram.png" alt="Placa do PS4 Slim com os chips de RAM do bloco 2/3 marcados em vermelho" width="100%">
</p>

### Exemplo: NOR

Quando a UART fica em branco, a NOR (sem a flag de UART) é marcada na placa:

<p align="center">
  <img src="docs/placa_nor.png" alt="Placa do PS4 com a NOR marcada em vermelho" width="45%">
</p>

> Atenção: **DCT** pode ser falha de conexão (solda/reballing) na APU. Trocar a RAM nem sempre resolve.
> O programa indica onde olhar, o diagnóstico final é da bancada.

## Estado atual

* **Slim:** completo (mapa DCT da wiki repair.wiki, "Playstation 4 Fault finding with UART").
* **Pro:** mesmo mapa de blocos do Slim; RAM, APU, SYSCON, NOR e cristal marcados.
* **Fat:** o bloco 0/1 foi confirmado na bancada (verso: chips 6 e 8; frente: chips 3 e 7, espelhados). Os demais blocos seguem o mesmo espelhamento e faltam conferir; RAM (16 chips), APU, SYSCON, NOR e cristal marcados.
* Ainda **não foi testado com uma placa real**, só com logs de exemplo. Se algo estiver marcado no lugar errado, abra uma *issue*.

---

## ❤️ Apoie o projeto

O programa é gratuito e feito na bancada. Se ele te ajudou, considere apoiar o desenvolvimento:

<p align="center">
  <img src="docs/qrcode_pix.jpg" alt="QR Code Pix - Infinity Games InfoCell" width="260">
</p>

**Chave Pix (aleatória):**

```
8e0c215f-eba5-4356-8fe8-03354bed3522
```

---

Software por **Felipe Calmon** · Instagram [@infinitygamesinfo](https://instagram.com/infinitygamesinfo) · [infinitygames.com.br](https://www.infinitygames.com.br)

## Licença

Uso gratuito. O código-fonte é fechado e todos os direitos são reservados: não é permitido redistribuir o programa modificado nem se passar pelo autor.
