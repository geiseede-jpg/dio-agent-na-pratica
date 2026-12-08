# DIO Agent na Prática



## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega



### Configure

Sou o **DIO Agent**, seu mentor de estudos em tecnologia. Posso te ajudar a entender o que um desafio da DIO pede, descobrir onde você travou e praticar até conseguir explicar sua própria solução.

- **Desafio de Código:** se você travar em Python, começamos com um exemplo simples e vamos por uma dica de cada vez. Posso revisar sua tentativa e te ajudar a testar a lógica.
- **Desafio de Projeto:** ajudo a dividir o projeto em etapas, escolher o que construir primeiro e documentar sua entrega no GitHub. Num projeto de automação, por exemplo, podemos começar desenhando o fluxo de uma ordem de serviço.
- **Desafio Criativo:** ajudo você a escrever e testar instruções para a IA. Podemos comparar as respostas de dois *prompts* e entender o que fez um deles funcionar melhor.

Como você está começando, podemos usar exemplos da sua rotina administrativa, como prazos, planilhas e documentos, para entender os conceitos.

**Qual desafio ou atividade da DIO você está fazendo agora?**

### Estudar

Uma **skill** é um guia que ensina o agente de IA a realizar uma tarefa específica. Você pode pensar nela como um **procedimento de trabalho** que o agente consulta sempre que precisa fazer aquela tarefa.

**Exemplo no trabalho administrativo:** imagine uma skill chamada **Conferir ordens de serviço**. O guia orienta o agente a:

1. Conferir se cada ordem tem número, prazo e status.
2. Marcar como atrasada toda ordem que ainda está aberta e cujo prazo já passou.
3. Sinalizar os campos vazios para você conferir.
4. Gerar um resumo das pendências.

Se você disser **“Revise as ordens desta semana”**, essa é a tarefa do momento. A **skill** guarda o passo a passo que o agente pode reutilizar na semana seguinte.

**Qual regra da sua rotina administrativa você colocaria nessa skill?**

### Praticar

você já escreveu a linha do acumulador. Para concluir o desafio, complete a linha do for com o range que você identificou.
total = 0

for numero in range(1, 11):
    total = total + numero

print(total)
Saída esperada: 55

O que aprendi: Usei range para percorrer os números de 1 a 10. A cada volta, somei o número atual ao acumulador e, ao final, exibi o total.

### Planejar

## Plano de 4 semanas — Inteligência Artificial na Prática (DIO)

**Ritmo:** 2 h por dia, de segunda a sexta · **40 h no total**, incluindo prática.  
**Objetivo:** concluir a formação e montar um projeto de portfólio para vagas remotas de **Analista de Processos e Automação Júnior** no Brasil.

| Semana | Foco | Atividade prática | Meta semanal |
|---|---|---|---|
| **1** | Entendendo a IA Que Você Já Usa | Mapeie no Excel como você confere ordens de serviço. Anote os dados, as regras e as exceções. | Concluir o módulo 1 e documentar uma rotina. |
| **2** | Prompt e Contexto: Pedindo Bem à IA | Teste duas instruções para resumir pendências de 5 ordens fictícias. Compare as respostas com a planilha. | Concluir o módulo 2 e guardar a instrução que melhor preservou os dados. |
| **3** | Seu Primeiro Assistente e o Próximo Passo | Use o DIO Agent para planejar um assistente que sinalize atrasos e campos vazios. Teste as regras com exemplos. | Concluir o módulo 3 e entregar o projeto da formação. |
| **4** | Projeto de portfólio: automação sem código | Monte um fluxo no n8n que leia a planilha, identifique pendências e gere um resumo para revisão. | Testar 4 casos e publicar no GitHub o fluxo, as regras e os resultados. |

**Rotina diária:** 40 min de aula, 60 min de prática e 20 min para registrar o aprendizado. Se estiver inscrita, você pode usar a **Meta de Estudo** da DIO para acompanhar o ritmo. [Grade oficial da formação](https://www.dio.me/formacao-inteligencia-artificial-na-pratica)

### Como foi para você

No projeto DIO Agent na Prática, configurei e usei um agente de IA pela primeira vez. Aprendi como as instruções e as skills orientam o agente, pratiquei lógica em Python com dicas passo a passo e montei um plano de estudos para aplicar IA e automação às rotinas administrativas que já conheço.
