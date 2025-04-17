
# Concept Art
## Personagem Aria
![personagem aria](https://raw.githubusercontent.com/lfernandoetec/zumbi/main/personagens/aria.png)

# 🎮 Game Design Document – "Faculdade Infectada"

## 1. Visão Geral

### Título do Jogo
**Faculdade Infectada**

### Gênero
Visual Novel / Terror / Sobrevivência / Drama

### Público-alvo
Adolescentes e adultos (16+) fãs de histórias interativas, zumbis e mistério.

### Plataforma
PC (Windows/Linux), Web (HTML5), Mobile (futuramente)

### Ferramenta Sugerida
Ren’Py (engine especializada em visual novels)

---

## 2. Premissa

Durante uma aula prática no laboratório de microbiologia de uma faculdade, um experimento com fungos dá errado e inicia uma infecção fúngica mortal que transforma humanos em criaturas violentas e canibais. Um grupo de 5 estudantes — cada um de um curso diferente — sobrevive ao surto inicial e deve escapar do campus e buscar pistas para encontrar uma cura.

---

## 3. Personagens Principais

| Nome   | Curso             | Personalidade          | Papel                          |
|--------|-------------------|------------------------|--------------------------------|
| Lara   | Biomedicina       | Inteligente e analítica| Cientista do grupo             |
| Victor | Educação Física   | Forte e impulsivo      | Protetor e explorador          |
| Ana    | Psicologia        | Empática e observadora | Laço emocional e tomada de decisões |
| Daniel | Computação        | Técnico e lógico       | Hackeia sistemas, rastreia pistas |
| Camila | Administração     | Líder nata             | Estratégia e decisões críticas  |

Cada personagem terá:
- Imagem padrão
- Expressões (feliz, sério, assustado, bravo, confuso)
- Roupa normal, roupa rasgada, ferido, etc.

---

## 4. Ambientes e Telas de Fundo

Cada ambiente deve ter:
- Versão limpa (antes do surto)
- Versão pós-surge (com sangue, danos, sombras)
- Versão noturna ou com iluminação alterada

| Ambiente                 | Descrição                     |
|--------------------------|-------------------------------|
| Laboratório de Microbiologia | Origem da infecção           |
| Sala de aula             | Primeiros confrontos          |
| Corredores escuros       | Fuga e exploração             |
| Biblioteca               | Reuniões secretas             |
| Refeitório               | Cena de confronto             |
| Reitoria                 | Último local da faculdade     |
| Cidade em ruínas         | Fase externa da faculdade     |

---

## 5. Estrutura de Fases e Progresso

### Capítulos:
1. **Contaminação** – Introdução e tutorial  
2. **Caos** – Fuga da faculdade  
3. **Alianças** – Decisões em grupo  
4. **Desconfiança** – Possíveis traições ou perdas  
5. **Cidade dos Mortos** – Exploração urbana  
6. **A Cura ou o Fim** – Finais múltiplos  

---

## 6. Sistema de Diálogo e Árvores de Decisão

Sistema de escolhas que afetam:
- Laços com os personagens
- Suas chances de sobrevivência
- Qual final será alcançado

Exemplo:

```
[Escolha: Ajudar colega ferido?]
  ├── Sim → Ganha confiança do grupo, perde tempo
  │     └── Novo ataque de zumbi
  └── Não → Ganha tempo, mas grupo desconfia de você
```

---

## 7. Música e Efeitos Sonoros

### Trilha Sonora:
- Tema principal melancólico
- Música ambiente para cada ambiente
- Trilha de perseguição
- Música de fim triste / esperança

### Efeitos Sonoros:
- Gritos distantes
- Passos e correria
- Portas trancadas
- Sons de zumbis
- Interações com objetos

---

## 8. Técnicas de Engajamento

- Cliffhangers ao fim dos capítulos
- Colecionáveis de lore (documentos, gravações)
- Diálogos personalizados por decisão
- Sistema de afinidade
- Finais múltiplos

---

## 9. Arquitetura de Arquivos

```
/game
├── /bg (imagens de fundo)
├── /sprites (personagens e expressões)
├── /sfx (efeitos sonoros)
├── /music (trilhas)
├── /scripts (.rpy com diálogos)
├── /assets (HUD, ícones)
└── config.rpy
```
