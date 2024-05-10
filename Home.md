Welcome to the readDiag.IA wiki!

Patrick coloque aqui as informações de seu projeto de mestrado


Para instalação do sistema faça

Baixe a versão do sistema ou atualize se já existe

git clone https://github.com/patrick23232/readDiag.IA 

cd readDiag_IA

Aponte para o master

git checkout master
git pull

Remova o env atual sem as bibliotecas de IA, antes veja quem existe de env
conda env list

Apague o env anterior
conda env remove -n readDiag.IA

instale o novo
conda env create -f environment.yml
conda activate readDiag.IA

pip install -e .