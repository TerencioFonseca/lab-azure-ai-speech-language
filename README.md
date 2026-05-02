# Lab: Azure AI Speech e Language Studio

Repositório de documentação do laboratório prático da trilha **Introdução a Serviços de IA na Cloud com Azure** da [DIO](https://www.dio.me/).

---

## Ferramentas utilizadas

- [Microsoft Azure AI Foundry](https://ai.azure.com/) (substituto atual do Speech Studio e Language Studio)
- Azure AI Speech Service
- Azure AI Language Service

> **Nota:** Os links originais do laboratório apontam para o Speech Studio e Language Studio separados. Em 2025, a Microsoft unificou essas ferramentas no **Azure AI Foundry**, que é a interface atual para criação e teste de soluções de IA com voz e linguagem.

---

## O que foi praticado

### 1. Speech to Text (Fala para Texto)

Testei o reconhecimento de fala em tempo real via agente de voz configurado no Foundry.

**Configurações utilizadas:**
- Latência configurada para 1000ms (padrão era 500ms)
- Idioma: Português Brasileiro

**Observações:**
- A detecção foi precisa, com boa compreensão de vocabulário técnico de licitações
- A latência de 1 segundo não comprometeu a experiência de uso
- O modelo demonstrou capacidade de interpretar contextos específicos, como análise de editais e verificação de documentos

**Caso de uso identificado:** transcrição de reuniões com fornecedores e registro automático de atas em sistemas de procurement.

---

### 2. Text to Speech (Texto para Fala)

Testei a síntese de voz com dois formatos de entrada: texto natural e SSML estruturado.

**Texto de teste utilizado:**

```
Atenção. Foi publicado um novo edital de pregão eletrônico pela Secretaria Municipal 
de Educação. O valor estimado é de duzentos e cinquenta mil reais. A sessão pública 
ocorrerá no dia quinze de maio de dois mil e vinte e seis, às nove horas.
```

**Vozes testadas:** Francisca (pt-BR), Antônio (pt-BR)

**Comparação: texto natural vs SSML**

| Critério | Texto natural | SSML estruturado |
|---|---|---|
| Naturalidade | Alta | Média |
| Pronúncia de termos técnicos | Muito boa | Boa |
| Pausas | Aplicadas corretamente pelo modelo | Forçadas, menos fluidas |
| Complexidade de implementação | Baixa | Alta |

---

## Principal insight técnico

> SSML não é sempre melhor do que texto bem escrito.

Os modelos neurais modernos da Azure já interpretam contexto, pontuação e vocabulário técnico com alta precisão. Ao testar o mesmo conteúdo em texto natural e em SSML com pausas e ênfases explícitas, o resultado mais natural foi obtido com **texto puro**.

**Conclusão prática:** SSML deve ser usado pontualmente para casos como soletração de siglas, troca de idioma no meio do áudio ou aplicação de estilos emocionais. Para a maioria dos cenários de produção, escrever bem o texto fonte entrega resultado superior com menor complexidade no código.

---

## Caso de uso real identificado

O serviço de Text to Speech tem aplicação direta em sistemas de licitações públicas para **acessibilidade**. Funcionários com deficiência visual poderiam ouvir editais publicados automaticamente, gerados a partir dos dados estruturados do [PNCP (Portal Nacional de Contratações Públicas)](https://pncp.gov.br/).

O fluxo seria:

```
Edital publicado no PNCP
        ↓
API consome os dados estruturados
        ↓
Backend C# monta o texto por extenso
        ↓
Azure Speech TTS gera o áudio
        ↓
Áudio disponibilizado para o usuário
```

---

## Referências

- [Azure AI Foundry](https://ai.azure.com/)
- [Documentação Azure Speech Service](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/)
- [Documentação Azure Language Service](https://learn.microsoft.com/pt-br/azure/ai-services/language-service/)
- [SSML para Azure TTS](https://learn.microsoft.com/pt-br/azure/ai-services/speech-service/speech-synthesis-markup)
- [Lab original: Explore Speech Studio](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/09-speech.html)
- [Lab original: Analyze text with Language Studio](https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Labs/06-text-analysis.html)
