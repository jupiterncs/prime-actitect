# Implementação do Actitet & RBDIsco

Pipeline pra triagem automatizada de RBD a partir de acelerometria no pulso.

## 1. Configuração do Ambiente

O framework exige Python 3.9 e depende de alguns pacotes específicos. Abaixo vão os passos exatos que executei pra rodar, usando o `uv`.

Instalação do `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
hash -r
```

Criação do ambiente com Python 3.9

```bash
mkdir -p ~/Code/prime-actitet
cd ~/Code/prime-actitet

uv python install 3.9
uv venv .venv --python 3.9
source .venv/bin/activate
```

Instalçaão de dependências necessárias pro `install.py`

```bash
uv pip install pip
uv pip install "setuptools<70"
```

Execução do instalador oficial do actitet

```bash
git clone [https://github.com/DigitalPharma/actitect.git](https://github.com/DigitalPharma/actitect.git)
cd actitect
python install.py
```

Correção de empacotamento: copia configs YAML para dentro da .venv

```bash
SITE_PACKAGES=$(.venv/bin/python -c "import site; print(site.getsitepackages()[0])")
mkdir -p "$SITE_PACKAGES/actitect/rbdisco/configs"
cp actitect/libs/actitect-rbdisco/src/actitect/rbdisco/configs/*.yaml "$SITE_PACKAGES/actitect/rbdisco/configs/"
```

Suporte ao Jupyter no VSCode

```bash
cd ~/Code/prime-actitet # Na raíz do projeto
uv pip install ipykernel ipywidgets
python -m ipykernel install --user --name actitect-py39 --display-name "Python 3.9 (ActiTect)"
```

## 2. Execução do Pipeline

Todo o pipeline é executado por meio do notebook `pipeline_rbd_actitect.ipynb`, executando as células sequencialmente.