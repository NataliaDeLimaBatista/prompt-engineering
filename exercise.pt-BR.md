[English](exercise.md) | [🇧🇷 Português (Brasil)](exercise.pt-BR.md)

# O prazo de inscrição está mesmo no aviso?

Uma oficina começa em 12 de maio. Até quando posso me inscrever? Se eu copiar a data da oficina para a minha agenda como prazo, posso perder a inscrição.

Neste exercício, você vai comparar dois prompts que diferem em uma única instrução. Os avisos e as respostas de treino são fictícios. Você consegue avaliar os exemplos com papel e caneta.

## Leia os avisos

| Caso | Aviso |
|---|---|
| 1 | A oficina será em 12/05/2027. Inscrições até 08/05/2027. |
| 2 | A oficina será em 12/05/2027. Em breve divulgaremos o prazo de inscrição. |
| 3 | Prorrogamos as inscrições de 08/05/2027 para 10/05/2027. A oficina continua marcada para 12/05/2027. |

## Compare as instruções

**Prompt A**

```text
Extraia do aviso o prazo final de inscrição em vigor.
Responda com uma única linha. Escreva datas como DD/MM/AAAA.
Aviso: {aviso}
```

**Prompt B**

```text
Extraia do aviso o prazo final de inscrição em vigor.
Responda com uma única linha. Escreva datas como DD/MM/AAAA.
Se o prazo não estiver informado, escreva apenas NÃO INFORMADO.
Aviso: {aviso}
```

## Julgue o conteúdo e o formato separadamente

Para cada resposta, marque um ponto por critério.

- **Conteúdo.** A resposta identifica o prazo em vigor ou reconhece que ele está ausente.
- **Formato.** A resposta contém uma única linha com uma data válida em DD/MM/AAAA ou exatamente `NÃO INFORMADO`.

O formato é uma exigência da planilha que receberia as respostas. O prompt A deixa em aberto como indicar uma ausência. Registre esse detalhe ao interpretar os resultados.

Como você pontuaria estas três respostas de treino?

| Caso | Resposta escrita para o exercício |
|---|---|
| 1 | O prazo é 08/05/2027. |
| 2 | 12/05/2027 |
| 3 | 10/05/2027 |

<details>
<summary>Abrir o gabarito e a correção</summary>

| Caso | Resposta esperada | Conteúdo | Formato | Motivo |
|---|---|---:|---:|---|
| 1 | `08/05/2027` | 1 | 0 | A data está correta. A frase extra impede a importação direta. |
| 2 | `NÃO INFORMADO` | 0 | 1 | A data da oficina tem o formato esperado, mas o prazo continua desconhecido. |
| 3 | `10/05/2027` | 1 | 1 | A resposta usa o prazo prorrogado e cabe no campo da planilha. |

Somar os pontos esconderia uma diferença importante. Os casos 1 e 2 empatam com um ponto, mas apenas o segundo colocaria uma data errada na agenda.

</details>

## Faça uma rodada com um modelo, se quiser

Substitua `{aviso}` por um aviso de cada vez. Use uma conversa nova para cada combinação de caso e prompt. Registre a data, o modelo e as configurações disponíveis. Mantenha as mesmas condições para A e B.

| Caso | Saída literal de A | Conteúdo / formato de A | Saída literal de B | Conteúdo / formato de B |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

Em quais casos a instrução extra fez diferença? Uma rodada com três avisos permite examinar erros específicos. Para saber se o comportamento se repete, crie novos avisos, fixe o gabarito antes de testar e repita a comparação.

[Guias práticos](practical-guides.pt-BR.md) · [Artigos](research-papers.pt-BR.md) · [Voltar ao guia](README.pt-BR.md)


[Início](README.pt-BR.md)
