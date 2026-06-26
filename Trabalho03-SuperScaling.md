# Super-Resolução de Imagens com ESRGAN (Trabalho 03)

Este projeto aborda o desafio da super-resolução de imagens (upscaling), com o objetivo de reconstruir texturas e detalhes de alta frequência sem o aspecto borrado frequentemente gerado por otimizações matemáticas tradicionais.

Para solucionar esse problema, foi implementada uma arquitetura **ESRGAN** (Enhanced Super-Resolution Generative Adversarial Networks) adaptada com blocos densos residuais (RRDB). O treinamento substitui as métricas de erro padrão por uma função de perda combinada avançada, composta por:
* **Perceptual Loss:** Extração de características visuais utilizando uma rede VGG19 pré-treinada para garantir similaridade de texturas.
* **Adversarial Loss:** Utilização de uma rede adversarial relativística (RaGAN) para forçar o gerador a sintetizar bordas nítidas e detalhes realistas.
* **Charbonnier Loss:** Preservação da estrutura espacial básica da imagem.

A avaliação visual demonstra a superioridade desta arquitetura generativa em comparação ao *baseline* de interpolação bicúbica.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](Collab:https://colab.research.google.com/drive/17Rpu9JVug5wLJ_JUN8OCYLVM1fTO4hMb?usp=sharing)
