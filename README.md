# Jogo da Cobrinha - Super Edition

## Descrição

Versão simples do clássico jogo da cobrinha implementada com `turtle`. O jogador controla a cobra, coleta comida para aumentar a pontuação e evita colisões com as bordas e o próprio corpo. Há uma comida especial que concede pontos extras.

## Requisitos

- Python 3.8 ou superior
- Biblioteca padrão `turtle` (já incluída no Python)
- `winsound` (opcional, apenas no Windows, para efeitos sonoros)

## Arquivos importantes

- [app.py](app.py): Código principal do jogo.
- [recorde.txt](recorde.txt): Arquivo usado para armazenar o recorde entre execuções.

## Instalação

1. Certifique-se de ter o Python 3 instalado: https://www.python.org/
2. (Opcional) Crie um ambiente virtual:

```bash
python -m venv .venv
.
```

Nenhum pacote externo é necessário.

## Como executar

Abra um terminal na pasta do projeto e execute:

```bash
python app.py
```

O jogo abre em uma janela gráfica usando `turtle`.

## Controles

- Setas do teclado ou `W/A/S/D`: mover a cobrinha
- `P`: pausar/retomar
- `R`: reiniciar (apenas durante o jogo)
- `Q`: sair do jogo
- `1`, `2`, `3`, `4`: selecionar dificuldade no menu inicial
- `ESPAÇO`: jogar novamente após Game Over
- `M`: voltar ao menu principal

## Dificuldades

As dificuldades disponíveis (e seus nomes) estão definidas no código e alteram a velocidade do jogo:

- 1 — Fácil
- 2 — Médio (padrão)
- 3 — Difícil
- 4 — Impossível

## Recorde

O recorde é salvo automaticamente no arquivo `recorde.txt` na mesma pasta do projeto. Caso o arquivo não exista, ele será criado ao atingir um novo recorde.

## Som

Se você estiver no Windows e o módulo `winsound` estiver disponível, efeitos sonoros serão reproduzidos. Em outros sistemas operacionais, o jogo funciona normalmente, porém sem sons.

## Observações e melhorias possíveis

- Adicionar suporte multiplataforma para som (bibliotecas como `pygame`)
- Salvar múltiplos recordes ou histórico
- Ajustar tamanho da janela e escala para telas diferentes

---

Se quiser, posso:

- Rodar o jogo aqui para testar (se desejar, indique qual terminal usar)
- Adicionar um `requirements.txt` ou instruções de empacotamento
