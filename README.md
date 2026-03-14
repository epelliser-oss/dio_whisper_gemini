# dio_whisper_gemini


# 🎙️ Conversando por Voz com IA (Whisper + Gemini)

## 📌 Sobre o Projeto
Este projeto é uma adaptação do laboratório "Conversando por Voz com o ChatGPT utilizando Whisper, OpenAI e Python" da plataforma DIO. 

O objetivo original era criar um assistente virtual capaz de transcrever áudios e gerar respostas inteligentes. No entanto, para contornar a barreira financeira das APIs pagas da OpenAI, **este projeto foi totalmente adaptado para utilizar apenas ferramentas gratuitas e de código aberto**, demonstrando capacidade de resolução de problemas e otimização de recursos.

## 🛠️ Tecnologias e Adaptações Utilizadas
* **Python:** Linguagem principal do projeto.
* **Google Colab (T4 GPU):** Ambiente de execução em nuvem utilizado para rodar o código e processar o áudio rapidamente usando aceleração de hardware.
* **Whisper (Open-Source):** Em vez da API paga da OpenAI, foi utilizado o modelo `base` de código aberto do Whisper, rodando localmente na máquina virtual do Colab para a transcrição do áudio (Speech-to-Text).
* **Google Gemini API (`gemini-2.0-flash`):** Substituiu a API do ChatGPT (OpenAI) para atuar como o "cérebro" do assistente, processando o texto transcrito e gerando respostas de forma rápida e totalmente gratuita.

## 🚀 Como Funciona
1. **Upload do Áudio:** O usuário faz o upload de um arquivo de áudio (ex: `.mp3` ou `.wav`) com uma pergunta ou comando no Google Colab.
2. **Transcrição (Ouvido):** O modelo local do Whisper processa o áudio e o transforma em texto escrito.
3. **Processamento (Cérebro):** O texto é enviado para a API do Google Gemini.
4. **Resposta:** O Gemini analisa a requisição e devolve uma resposta inteligente em formato de texto.

## 👨‍💻 Sobre o Autor
Sou um entusiasta de tecnologia dando meus primeiros passos na programação em Python. Vindo de uma forte bagagem na área de humanas, estou descobrindo como a lógica de programação e as ferramentas de Inteligência Artificial podem ser acessíveis e transformar processos do dia a dia. Este projeto marca um passo importante nos meus estudos práticos de integração de APIs e processamento de linguagem natural.

---
*Projeto desenvolvido como parte dos estudos práticos de Inteligência Artificial e Python na DIO.*
