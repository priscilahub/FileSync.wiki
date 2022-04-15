### À medida que as empresas crescem é comum que elas obtenham muitos arquivos e estes devam ser acessados a todo momento.

E muitas vezes elas possuem servidores que estão em locais diferentes, então pode ser mais complicado trabalhar com o gerenciamento de backups, recuperações em casos de desastres etc. Por isso hoje em dia se precisarmos de alta disponibilidade configuramos 2 servidores físicos e um DFS entre eles para eles ficarem disponíveis.

### Mas agora você pode centralizar todos os seus arquivos no Azure utilizando o Azure File Sync.
Ele é uma forma de modernizarmos nossos servidores de arquivos. E como ele funciona?

O seu servidor e o Azure estarão em sincronismo o tempo todo por meio dos protocolos FileRest-Https, sem a necessidade de espalhar dados em servidores que estão em locais diferentes garantindo um acesso mais rápido aos arquivos em nuvem.

O legal disso tudo e que todos os arquivos estarão armazenados no azure, e com isso você poderá ganhar com disponibilidade, garantia de serviço, segurança em alguns casos reduzir a necessidade de ter muitos servidores no local.

Você poderá usar o **Cloud Tier** que quando habilitado trará uma experiência de uso aonde nem todos os arquivos que estão em cash local precisam ficar em disco local ou seja, os arquivos acessados com maior frequência são armazenados em cache localmente no servidor e os arquivos acessados com menos frequencia são armazenados no Azure File Share.

Mas os arquivos que ficarem em cloud poderão ser visualizados no local por que o namespace deles ficarão visíveis e quando eu clicar nesse arquivo ele vai fazer o downlod do cloud para abrir no meu ambiente local.

Além disso é possível ter um servidor central, com acesso a vários sites que serão alimentados com o cash desses arquivos. 
- Se um servidor falhar? 
Problema nenhum, basta reinstalar o agente do file sync em outro servidor e seus usuários terão acesso aos arquivos novamente em minutos.

![image](https://user-images.githubusercontent.com/82181228/163499498-358f4d02-2416-4379-956f-994debecfaea.png)

Tudo isso é feito configurando um **Azure File Share** em um **Storage Account**, e instalando um **agente do filesync em seu servidor Windows**.
1. Começamos com a criação de um **Storage Sync Service** que é o recurso que permite a criação do Sync group.
2. O **Sync group** é um objeto que contém as relações entre um cloud endpoint e um server endpoint é deve ser criado posteriormente.
3. O **Cloud Endpoint** é representado por um File Share em nuvem, que está dentro do Storage Account, estes irão armazenar os arquivos sincronizados.
4. O **Server Endpoint** definirá um disco ou mapeamento no servidor local que será sincronizado com um Azure. Pode ser uma pasta específica dentro de um volume ( D:/Fotos) ou a raiz do volume (D:/) que deve ser registrado pelo agente do file sync.

 
![image](https://user-images.githubusercontent.com/82181228/163499695-02cbb8bf-b69a-49e7-b85d-3fb9ea9406f6.png)


**Eu gostei e quero implementar como eu faço agora?**
Precisamos nos atentar aos pré-requisitos e planejamento de uma topologia antes de trabalhar com o Azure File Sync, mas este vai ser um assunto para um próximo tópico. 



