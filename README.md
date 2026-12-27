# Painel Garmin + Claude

**Meus treinos e minha recuperação na tela do Mac, atualizados sozinhos.**

🔗 **[Ver a apresentação completa no portfólio](https://lucaspacifico0.github.io/Portfolio/projetos/painel-garmin.html)**

![Hoje](imagens/hoje.webp)

*Hoje. Energia do dia, sono, prontidão e a fadiga de cada músculo no corpo em 3D.*

> Este repositório é uma **vitrine**: apresenta o projeto e não contém o código-fonte.
>
> As telas usam dados fictícios. A fadiga muscular é uma estimativa, não uma medida médica. Projeto pessoal, sem vínculo com a Garmin ou a Anthropic.

## Sobre o projeto

O relógio coleta muita coisa, mas a resposta fica espalhada em várias telas do celular. Eu queria abrir o computador e entender o dia de uma vez.

Por isso criei um widget que fica na mesa do Mac, busca os dados do Garmin sozinho e junta tudo em um painel: como estou hoje, quanto treinei e como venho evoluindo.

| | |
|---|---|
| **Papel** | Projeto pessoal, criado com o Claude |
| **Onde roda** | Widget nativo no macOS |
| **Atualização** | A cada 15 minutos |
| **Situação** | Em uso |

## O que ele faz

- **Como estou hoje:** Energia, sono, variabilidade cardíaca, prontidão e carga da semana no topo da tela.
- **Corpo em 3D:** Um modelo que gira e pinta cada músculo conforme a fadiga estimada dos últimos treinos.
- **Ficha pelo Claude:** Mando o treino de musculação na conversa, e ele aparece no widget em segundos. Se o Mac estiver desligado, entra quando ligar.
- **Volume e zonas:** Horas por semana, tipo de treino e tempo em cada zona de frequência cardíaca.
- **Constância:** Um ano de treinos em um mapa de calor, com as conexões entre os esportes.
- **Calendário:** Cada treino no seu dia, com cor por modalidade.

## Telas

### Volume e zonas

Doze semanas de treino, duração média e intensidade.

![Volume e zonas](imagens/volume.webp)

### Constância e conexões

O ano inteiro de treinos e como as modalidades se relacionam.

![Constância e conexões](imagens/constancia.webp)

### Desempenho

Ritmo na corrida, eficiência aeróbica e séries por músculo.

![Desempenho](imagens/desempenho.webp)

### Calendário

O mês de treinos, dia a dia.

![Calendário](imagens/calendario.webp)

## Como funciona

1. **O relógio registra:** Treinos, sono e recuperação vão para a conta do Garmin.
2. **O coletor busca:** Um programa em Python lê os dados novos a cada 15 minutos e guarda no próprio Mac.
3. **O Claude completa:** A ficha de musculação enviada em conversa entra junto com os dados do relógio.
4. **O widget mostra:** O painel se atualiza sozinho, sem abrir aplicativo nenhum.

## Tecnologia

| Parte | O que usa |
|---|---|
| Coleta | Python |
| Painel | HTML, JavaScript e WebGL para o corpo em 3D |
| Widget | Janela nativa do macOS, aberta no login |
| Assistente | Claude, para registrar treinos em conversa |
| Privacidade | A senha não fica salva e os dados ficam no computador |

## Situação atual

Em uso no dia a dia.

---

Feito por **Lucas Pacífico** · [Portfólio](https://lucaspacifico0.github.io/Portfolio) · [LinkedIn](https://www.linkedin.com/in/lucas-pacifico/) · [GitHub](https://github.com/LucasPacifico0)

© 2026. As imagens deste repositório não podem ser reutilizadas sem autorização.
