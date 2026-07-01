Visualizador AR para Impressão 3D
Este projeto consiste em uma aplicação de Realidade Aumentada (AR) desenvolvida em Unity com a integração da Vuforia Engine. O objetivo principal é permitir a visualização tridimensional de modelos de peças antes de sua fabricação em impressoras 3D, facilitando a análise de escala, proporção e detalhes antes do processo de impressão.

Como Funciona
O sistema utiliza a tecnologia de Image Targets (rastreamento de alvos). Ao apontar a câmera do dispositivo para um QR Code (ou imagem alvo) pré-configurado, o aplicativo reconhece o padrão e realiza a ancoragem (ancoragem física) do modelo 3D correspondente sobre o alvo. Isso permite que o usuário inspecione o modelo de diferentes ângulos no mundo real.

Principais Funcionalidades
Rastreamento de Precisão: Ancoragem estável de modelos 3D sobre alvos físicos.

Visualização em Escala Real: Auxílio na verificação de dimensões físicas antes da impressão.

Suporte a Múltiplos Modelos: Sistema escalável que associa diferentes QR Codes a diferentes modelos 3D.

Estrutura do Projeto
O projeto segue a estrutura padrão de desenvolvimento Unity:
/
├── Assets/             # Contém os modelos 3D (.obj/.fbx), materiais, banco de dados Vuforia e Cenas.
├── Packages/           # Dependências e módulos (Vuforia Engine, XR Core).
├── ProjectSettings/    # Configurações de build, input e qualidade.
└── Library/            # Arquivos gerados pelo Unity para compilação.
<img width="1280" height="2772" alt="Screenshot_2026-06-30-22-14-26-310_com DefaultCompany arapp" src="https://github.com/user-attachments/assets/bab52d70-e44d-4f83-96bc-52239f17fb7c" />
<img width="1280" height="2772" alt="Screenshot_2026-06-30-22-14-36-309_com DefaultCompany arapp" src="https://github.com/user-attachments/assets/3b704b95-a6f2-4dce-aa1c-2732c9b4b274" />
<img width="1280" height="2772" alt="Screenshot_2026-06-30-22-16-14-395_com DefaultCompany arapp" src="https://github.com/user-attachments/assets/43930303-fc51-48b6-b0a5-1b4232610d24" />
<img width="1280" height="2772" alt="Screenshot_2026-06-30-22-16-23-296_com DefaultCompany arapp" src="https://github.com/user-attachments/assets/f48d3f8b-f607-4d66-8c4c-5ac41a750fd0" />

