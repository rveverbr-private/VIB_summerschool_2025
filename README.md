# AI_summerschool

setup env:

conda create -- name ai_summerschool python=3.12
conda activate ai_summerschool

pytorch with cuda support (optional):
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121 # or whichever cuda version matches your device

pip install -r requirements.txt
pip install -e .


