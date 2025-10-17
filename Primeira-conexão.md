Para conectar ao Cannonau, é necessário algumas etapas iniciais:

1. Primeiramente, instale o programa "Open ssh" no seu OS
2. Solicite que algum administrador do cluster crie uma conta de usuário para você. 
3. Para conectar-se, basta digitar "ssh usuário@10.81.3.201" (substitua "usuário" pelo nome do usuário criado pelo administrador do cluster)

A conexão deve ser feita a partir da rede do aggeu, sendo possível usar as redes de wifi "IAM" e "adega", a rede cabeada do aggeu ou o VPN da fiocruz-PE

Após conectar pela primeira vez, é fortemente recomendado que você troque a senha para uma senha pessoal, utilizando o comando `passwd`


Caso deseje otimizar o processo de conexão, edite o arquivo .ssh/config do seu sistema pessoal, e inclua as linhas:

`Host cannonaui` <br>
`    Hostname 10.81.3.2`<br>
`    user <usuário>`