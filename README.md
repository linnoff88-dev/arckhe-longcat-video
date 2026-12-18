# LongCat-Video

[![LongCat-Video — vídeo longo aberto](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

O LongCat-Video é um modelo de inteligência artificial que cria vídeos, publicado de graça pela Meituan, uma grande empresa chinesa de tecnologia. Você descreve uma cena em texto, ou entrega uma imagem ou o começo de um vídeo, e ele gera a continuação em 720p a 30 quadros por segundo, inclusive vídeos de vários minutos. A versão Avatar recebe uma foto e um áudio e faz a pessoa falar com a boca sincronizada. Serve para quem produz vídeo e quer rodar tudo no próprio servidor, sem pagar por crédito. Precisa de uma placa de vídeo NVIDIA grande e de 80 a 160 GB de disco para os modelos.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-longcat-video/guia/**

## Em poucas linhas

- **13,6 bilhões de parâmetros**, um modelo só para texto → vídeo, imagem → vídeo e continuação de vídeo.
- **Vídeo de minutos** sem perder cor nem qualidade (treinado continuando vídeos).
- **720p a 30 fps**: rascunho em 480p, refinamento por LoRA, atenção esparsa por blocos e 16 passos em vez de 50+.
- **LongCat-Video-Avatar 1.5** (21/05/2026): foto + áudio viram pessoa falando, sincronia pelo Whisper-Large, 8 passos, modo int8.
- **Licença MIT** no código e nos pesos.

## Início rápido

```bash
git clone https://github.com/linnoff88-dev/arckhe-longcat-video.git && cd LongCat-Video
conda create -n longcat-video python=3.10 && conda activate longcat-video
pip install torch==2.6.0+cu124 torchvision==0.21.0+cu124 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/cu124
pip install ninja psutil packaging flash_attn==2.7.4.post1
pip install -r requirements.txt
huggingface-cli download meituan-longcat/LongCat-Video --local-dir ./weights/LongCat-Video
torchrun run_demo_text_to_video.py --checkpoint_dir=./weights/LongCat-Video --enable_compile
```

## Origem

Espelho de [meituan-longcat/LongCat-Video](https://github.com/meituan-longcat/LongCat-Video) (Meituan LongCat Team, licença MIT), com guia do [ARCKHÉ AI](https://linnoff88-dev.github.io/arckhe-longcat-video/guia/). O README original está em [README.upstream.md](README.upstream.md). Relatórios técnicos: [LongCat-Video (arXiv 2510.22200)](https://arxiv.org/abs/2510.22200) e [Avatar 1.5 (arXiv 2605.26486)](https://arxiv.org/abs/2605.26486).
