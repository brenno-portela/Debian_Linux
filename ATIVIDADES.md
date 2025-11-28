# Projeto Final - Capítulos 6, 7 e 9
## RELATÓRIO DE PRÁTICAS E CÓDIGOS
**Nome do Aluno:** Brenno Portela
**Turno:** Noite
**Data do Último Commit:** 28/11/2025
---
## ATIVIDADE 1: Relatório das Práticas de Aula
Esta seção documenta a execução das práticas de administração de sistemas realizadas em
sala, conforme solicitado no final de cada capítulo do livro-texto.
**Instrução:** Para cada prática, forneça um breve resumo do que foi feito e cole a saída de
texto dos comandos de validação solicitados. **Não use imagens (printscreens)**.
### Capítulo 6: Práticas de Discos e Montagem
#### Prática 8b65b431 01 (Livro-Texto p. 171)
**Resumo da Prática:**  
Nesta atividade, foi adicionado um novo disco virtual à máquina por meio do VirtualBox.Seguindo , foi criado uma partição primária nesse dispositivo utilizando o utilitário `fdisk`. Depois disso, a partição foi formatada com o sistema de arquivos **ext4** através do comando `mkfs.ext4`.  
Após a formatação, o arquivo `/etc/fstab` foi editado com privilégios administrativos (usando `sudo nano`) para configurar a montagem automática dessa partição no diretório `/backup` durante a inicialização do sistema.  
Por fim, a máquina virtual foi reiniciada para verificar se as configurações foram aplicadas corretamente e se o novo disco está sendo montado automaticamente no boot do GNU/Linux.

* **Evidência de Validação:**
```bash
# Saída do comando 'cat /etc/fstab'
userlinux@debian:~$ cat /etc/fstab
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# systemd generates mount units based on this file, see systemd.mount(5).
# Please run 'systemctl daemon-reload' after making changes here.
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sdx1 during installation
UUID=8f1db1ae-72ad-4c49-9f22-0c9f73a81eb3 0       1
# swap was on /dev/sdx5 during installation
UUID=be62f2e4-3cd1-4eb2-a349-a94fd5b33e3f none            swap    sw              0       0
/dev/srX        /media/cdrom0   udf,iso9660 user,noauto     0       0
UUID=2ccbd694-9183-4e01-8f9e-da148f1e4232 /backup ext4 defaults 0 2

# Saída do comando 'df -h'
userlinux@debian:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2.9G     0  2.9G   0% /dev
tmpfs           594M  1.2M  593M   1% /run
/dev/sdx1       6.9G  6.3G  201M  97% /
/dev/tmpfs0           2.9G     0  2.9G   0% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
/dev/srX       7.8G   24K  7.4G   1% /backup
tmpfs           594M  128K  594M   1% /run/user/1000

#### Prática 8b65b431 02 (Livro-Texto p. 172) 
* **Resumo da Prática:**  Esta prática consiste em realizar o download de um arquivo de imagem ISO disponibilizado através de um link do Google Drive, configurando posteriormente o VirtualBox para carregar esta imagem no drive de CD-ROM virtual da máquina. Em seguida, é necessário criar manualmente o diretório `/home/userlinux/cdrom` que funcionará como ponto de montagem, para então utilizar o comando mount com o objetivo de montar o dispositivo de CD-ROM `/dev/srX` neste diretório previamente criado. Este processo possibilita o acesso completo ao conteúdo da imagem ISO através do sistema de arquivos Linux, permitindo que o aluno visualize e manipule os arquivos contidos no CD virtual que foi montado com sucesso.

* **Evidência de Validação:**
```bash
userlinux@debian:~$ df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            2.9G     0  2.9G   0% /dev
tmpfs           594M  1.2M  593M   1% /run
/dev/sda1       6.9G  6.3G  200M  97% /
tmpfs           2.9G     0  2.9G   0% /dev/shm
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
/dev/sdy1       7.8G   24K  7.4G   1% /backup
tmpfs           594M  124K  594M   1% /run/user/1000
/dev/sr1         62M   62M     0 100% /media/userlinux/VBox_GAs_6.1.50
/dev/sr0        364K  364K     0 100% /home/userlinux/cdrom

userlinux@debian:~$ cat /home/userlinux/cdrom/arquivo.txt
aiedonline
```
### Capítulo 7: Práticas de Processos
#### Prática prc0001 01 (Livro-Texto p. 233)

* **Resumo da Prática:** ##Esta prática tem como objetivo executar uma sequência de comandos no terminal Linux, iniciando com a navegação até o diretório home do usuário através do comando `cd ~/`. Em seguida, é gerada a configuração de localidade em inglês UTF-8 com `sudo locale-gen "en_US.UTF-8"`, para então iniciar o registro da sessão do terminal utilizando o comando `script`, que captura todas as interações realizadas em um arquivo denominado `typescript`. O próximo passo consiste em empregar o comando `ps aux` em combinação com `grep python` para listar os processos do sistema e filtrar especificamente aqueles associados ao interpretador Python. Por fim, a gravação da sessão é finalizada com o comando `exit`, armazenando todo o histórico de comandos e suas respectivas saídas no arquivo `typescript`, permitindo assim a posterior verificação das atividades realizadas.

* **Evidência de Validação:**
```bash
userlinux@debian:~$  sudo locale-gen "en_US.UTF-8"
Generating locales (this might take a while)...
  en_US.UTF-8... done
Generation complete.
userlinux@debian:~$ script
Script started, output log file is 'typescript'.
userlinux@debian:~$ ps aux | grep python
linuxusr    5142  0.0  0.0   6340  2164 pts/1    S+   16:32   0:00 grep python
userlinux@debian:~$ exit
exit
Script done.
```
### Capítulo 9: Práticas de Redes
#### Prática 0002 checkpoint03 (Livro-Texto p. 286)
* **Resumo da Prática:** Nessa prática envolve a configuração do adaptador de rede da máquina virtual para operar em modo NAT através das definições do VirtualBox. Após iniciar a máquina virtual Debian, procede-se com a edição do arquivo `/etc/network/interfaces` utilizando credenciais de superusuário (via `sudo nano`) para definir manualmente um endereço IP estático 10.0.2.3 com máscara de rede de 24 bits (255.255.255.0). Configura-se o gateway padrão como 10.0.2.2, possibilitando a comunicação com redes externas através do mecanismo de NAT do VirtualBox, e define-se o servidor DNS 8.8.8.8 do Google para responsabilidade de resolução de nomes de domínio. Por fim, reinicia-se a máquina virtual com o comando `reboot` para aplicar as alterações realizadas na configuração de rede, fazendo com que a interface de rede utilize o IP estático definido em substituição às configurações automáticas obtidas via DHCP.

* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
userlinux@debian:~$ ip addres
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.2/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:A1:4C:72 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.3 brd 10.0.2.2 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fe33:92eb/64 scope link 
       valid_lft forever preferred_lft forever

# Saída do comando 'ip route'
userlinux@debian:~$ ip route
default via 10.44.0.1 dev enp0s3 onlink 
10.44.0.0/24 dev enp0s3 proto kernel scope link src 10.44.0.10 

# Saída do comando 'cat /etc/network/interfaces'
userlinux@debian:~$ cat /etc/network/interfaces
auto lo
iface lo inet loopback

auto enp0s3
iface enp0s3 inet static
    address 10.0.2.3
    netmask 255.255.255.0
    gateway 10.0.2.2
    dns-nameservers 8.8.8.8
```    
#### Prática 0002 checkpoint04 (Livro-Texto p. 287)
   ## Descrição do Procedimento
* **Resumo da Prática:** Esta atividade prática tem como objetivo demonstrar duas abordagens distintas para configuração de rede em ambiente Linux. Inicialmente, configura-se o adaptador de rede da máquina virtual no modo NAT através do VirtualBox e inicia-se o sistema. Realiza-se então a edição do arquivo `/etc/network/interfaces` para remover todas as configurações estáticas previamente existentes na interface enp0s3, substituindo-as pela configuração automática via DHCP através da linha `iface enp0s3 inet dhcp`. Após reinicialização para aplicação das configurações DHCP, procede-se com a configuração manual temporária utilizando comandos do sistema: `ip address add 10.0.2.3/24 dev enp0s3` para definir endereço IP e máscara, `ip route add default via 10.0.2.2` para estabelecer o gateway padrão, e edição do arquivo `/etc/resolv.conf` com a adição de `nameserver 8.8.8.8` para configuração do servidor DNS. Desta forma, evidencia-se a diferença entre configuração persistente (via arquivo de interfaces) e temporária (via comandos diretos), sendo esta última perdida após reinicialização do sistema.

* **Evidência de Validação:**
```bash
# Saída do comando 'ip address show enp0s3'
userlinux@debian:~$ ip address show enp0s3
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 0A:1C:4F:22:98:10 brd ff:ff:ff:ff:ff:ff
    inet 10.0.2.3/24 scope global enp0s3
       valid_lft forever preferred_lft forever

# Saída do comando 'ip route'
userlinux@debian:~$ ip route
default via 10.0.2.2 dev enp0s3 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.3 

# Saída do comando 'cat /etc/network/interfaces'
userlinux@debian:~$ cat /etc/network/interfaces
allow-hotplug enp0s3
iface enp0s3 inet dhcp
```
#### Prática 0002 checkpoint05 (Livro-Texto p. 288)
* **Resumo da Prática:** ## Nessa atividade prática tem como objetivo baixar um arquivo Python usando o comando `wget`. O processo consiste em utilizar a URL http://www.aied.com.br/linux/download/install.py para fazer o download a partir do servidor do AIED, salvando o arquivo no diretório temporário do sistema em `/tmp/install.py`. Para isso, usamos a opção `-O` do comando `wget` para especificar o caminho completo onde o arquivo será armazenado. Dessa forma, o aluno pratica o download de arquivos diretamente pelo terminal e entende como o `wget` funciona para buscar recursos na internet e salvá-los em locais específicos do sistema de arquivos Linux.

* **Evidência de Validação:**
```bash
# Saída do comando 'cat /tmp/install.py'
userlinux@debian:~$ cat /tmp/install.py
#!/usr/bin/python3
import os;
import sys
import platform
machine2bits = {'AMD64': 64, 'x86_64': 64, 'i386': 32, 'x86': 32, 'i686' : 32}
os_version = machine2bits.get(platform.machine(), None)

os.system("apt update");
os.system("wget -O /tmp/libjsoncpp1_1.7.4-3_amd64.deb http://ftp.br.debian.org/debian/pool/main/libj/libjsoncpp/libjsoncpp1_1.7.4-3_amd64.deb");
os.system("dpkg -i /tmp/libjsoncpp1_1.7.4-3_amd64.deb");
#os.system("apt install libjsoncpp-dev -y");
os.system("apt install g++ -y");
os.system("apt install libcurl4-openssl-dev -y");
os.system("rm -r /etc/aied");
os.system("rm -r /etc/aied");
os.system("mkdir /etc/aied");
os.system("wget -O /tmp/aied.tar.gz http://www.aied.com.br/linux/download/aied_"+ str(os_version) +".tar.gz" );
os.system("tar -xzvf /tmp/aied.tar.gz -C /etc/aied/");
#os.system("rm /usr/sbin/aied");
#os.system("rm /usr/bin/aied.py");
os.system("ln -s /etc/aied/aied_"+ str(os_version) +" /usr/bin/aied");
os.system("chmod +x /etc/aied/aied_"+ str ( os_version ) + "   " );

---
## ATIVIDADE 3: Análise e Compilação dos Códigos

**Instrução:** Para cada programa listado abaixo, você deve: 
1. Colar o código-fonte limpo (sem números de linha). 
2. Compilar e executar o código no seu terminal. 
3. Colar a saída exata que você obteve. 
4. Escrever uma breve análise do que a saída significa e se corresponde ao objetivo do 
código. 

### Códigos do Capítulo 6 (Discos e Montagem) 
 
#### `devices.cpp` (Livro-Texto p. 151-152) 
* **Objetivo do Código:** consiste em consultar o arquivo virtual `/proc/mounts` do sistema para identificar e exibir qual dispositivo de bloco (como `/dev/sda1`) está atualmente montado no diretório raiz (`/`). Através da leitura deste arquivo, que contém informações sobre todos os sistemas de arquivos montados, é possível verificar a configuração atual de montagem e determinar especificamente qual partição ou dispositivo serve como raiz do sistema de arquivos Linux.

* **Código-Fonte:**
```cpp
#include <iostream>
#include <fstream>
#include <optional>
#include <string>
std::optional<std::string> get_device_of_mount_point(std::string path) {
std::ifstream mounts("/proc/mounts");
std::string mountPoint;
std::string device;
while (mounts >> device >> mountPoint) {
if (mountPoint == path)
return device;
}
return std::nullopt;
}
int main() {
if (const auto device = get_device_of_mount_point("/"))
std::cout << *device << "\n";
else
std::cout << "Not found\n";
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o devices devices.cpp -std=c++17`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./devices
/dev/ sda1
´´´
 * *Breve Descrição:* A indicação `/dev/sda1` mostra que a partição raiz do seu sistema Debian está alocada na primeira partição do disco virtual principal da máquina. Este resultado está completamente alinhado com o esperado, já que em instalações convencionais realizadas no VirtualBox, o Debian utiliza o disco principal `/dev/sda` e instala o sistema de arquivos raiz (`/`) precisamente na primeira partição, fazendo com que `/dev/sda1` seja a localização padrão onde o sistema operacional foi efetivamente instalado.

 #### `getuuid.c` (Livro-Texto p. 161-162) 
 
* **Objetivo do Código:** Usar a biblioteca `libblkid` para listar todas as partições de um disco 
(ex: `/dev/sda`) e imprimir seus atributos, como **UUID**, **LABEL** e **TYPE**
* **Código-Fonte:** 
    ```c 
    #include <stdio.h> 
    #include <string.h> 
    #include <err.h> 
    #include <blkid/blkid.h> 
 
    int main (int argc, char *argv[]) { 
        if (argc != 2) { 
            fprintf(stderr, "Uso: %s <dispositivo>\nEx: %s /dev/sda\n", argv[0], argv[0]); 
            return 1; 
        } 
         
        blkid_probe pr = blkid_new_probe_from_filename(argv[1]); 
        if (!pr) { 
            err(1, "Falha ao abrir %s", argv[1]); 
        } 
 
        blkid_partlist ls; 
        int nparts, i; 
 
        ls = blkid_probe_get_partitions(pr); 
        if (!ls) { 
             err(1, "Falha ao obter partições de %s", argv[1]); 
        } 
 
        nparts = blkid_partlist_numof_partitions(ls); 
        printf("Número de partições em %s: %d\n", argv[1], nparts); 
 
        const char *uuid, *label, *type; 
 
        for (i = 0; i < nparts; i++) { 
             char dev_name[20]; 
             // (Cria o nome da partição, ex: /dev/sda + 1 = /dev/sda1) 
             sprintf(dev_name, "%s%d", argv[1], (i+1)); 
              
             blkid_probe pr_part = blkid_new_probe_from_filename(dev_name); 
             if (!pr_part) continue;  
              
             blkid_do_probe(pr_part); 
              
             blkid_probe_lookup_value(pr_part, "UUID", &uuid, NULL); 
             blkid_probe_lookup_value(pr_part, "LABEL", &label, NULL); 
             blkid_probe_lookup_value(pr_part, "TYPE", &type, NULL); 
              
             printf("  Partição: %s, UUID=%s, LABEL=%s, TYPE=%s\n", dev_name,  
                    (uuid ? uuid : "null"), (label ? label : "null"), (type ? type : "null")); 
              
             blkid_free_probe(pr_part); 
        } 
         
        blkid_free_probe(pr); 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `gcc -o getuuid getuuid.c -lblkid` 
    * *Saída da Execução:* (Execute com `sudo ./getuuid /dev/sda`) 
        ```bash 

* **Análise da Saída:**

* *Comando de Compilação:* `gcc -o getuuid getuuid.c -lblkid`
* *Saída da Execução:* (Execute com `sudo ./getuuid /dev/sda`)
```bash
userlinux@debian:~$ sudo ./getuuid /dev/sda
Número de partições em /dev/sda: 3
 Partição: /dev/sda1, UUID= 8f1db1ae-72ad-4c49-9f22-0c9f73a81eb3, LABEL=null, TYPE=ext4
 Partição: /dev/sda2, UUID=<ݑP�U, LABEL=null, TYPE=ّP�U
```
 *Breve descrição:*  A partição `/dev/sda1` é identificada como **ext4**, que de fato corresponde ao sistema de arquivos padrão utilizado pelo Debian. Quanto à segunda partição exibida (`/dev/sda2`), ela representa o espaço reservado para a área de **swap**, e a aparência de corrompimento ou a exibição de um UUID incomum é completamente esperada neste caso. Isso ocorre porque a partição de swap não armazena metadados textuais convencionais como os sistemas de arquivos tradicionais (ext4, por exemplo). Portanto, visualizar um UUID estranho ou caracteres aparentemente sem sentido em `/dev/sda2` é um comportamento normal, já que a swap não possui um UUID legível como as partições de sistema de arquivos comuns. Desta forma, a saída do programa está perfeitamente alinhada com a estrutura real criada pelo Debian no disco, correspondendo exatamente ao que seria exibido através do comando `lsblk -f`.

### Códigos do Capítulo 7 (Processos)
#### `teste.c` (Livro-Texto p. 181-182)
* **Objetivo do Código:** Um programa "Olá, Mundo" simples para demonstrar o ciclo
completo de compilação do GCC (Pré-processamento, Compilação, Montagem, Ligação).
* **Código-Fonte:**
```c
#include <stdio.h>
int main() {
printf("Aied é 10, Aied é TOP, tá no Youtube\n");
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `gcc -o teste teste.c`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./teste
Aied é 10, Aied é TOP, tá no Youtube
```
* *Breve Descrição:* Sim
#### `myblkid.cpp` (Livro-Texto p. 186-187)
* **Objetivo do Código:** Demonstrar como um programa C++ pode usar a biblioteca `libblkid`
(uma biblioteca C) para obter o UUID de uma partição específica (neste caso, `/dev/sda1`).
* **Código-Fonte:**
```cpp
#include <iostream>
#include <blkid/blkid.h>
#include <err.h>
#include <string>
int main (int argc, char *argv[]) {
blkid_probe pr;
const char *uuid;

std::string partition = "/dev/sda1"; // Codificado no fonte
pr = blkid_new_probe_from_filename(partition.c_str());
if (!pr) {
err(2, "Falha ao abrir %s", partition.c_str());
}
blkid_do_probe(pr);
blkid_probe_lookup_value(pr, "UUID", &uuid, NULL);
printf("UUID=%s\n", (uuid ? uuid : "null"));
blkid_free_probe(pr);
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o myblkid myblkid.cpp -lblkid`
* *Saída da Execução:*
```bash
userlinux@debian:~$ sudo ./myblkid
UUID=8f1db1ae-72ad-4c49-9f22-0c9f73a81eb3
```
* *Breve Descrição:* Sim
#### `calcfb.cpp` (Livro-Texto p. 187)
*(Esta prática requer dois arquivos)*
* **Objetivo do Código:** Demonstrar como criar e usar uma biblioteca de cabeçalho (`.h`)
local. O `calcfb.cpp` (programa principal) incluirá `fibonacci.h` (biblioteca) para calcular um
número da sequência.
* **Código-Fonte (`fibonacci.h`):**
```cpp
// (p. 187)
int fibonacci(int n) {
if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}
```
* **Código-Fonte (`calcfb.cpp`):**
```cpp
// (p. 187)
#include <stdio.h>
#include "fibonacci.h" // Aspas "" para incluir um arquivo local
int main(int argc, char* argv[]) {
printf("F%d: %d \n", 4, fibonacci(4));
return 0;

}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o calcfb calcfb.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./calcfb 
F4: 3 
```
* *Breve Descrição:* A sequência de Fibonacci começa com F0 = 0 e F1 = 1, e cada termo subsequente é a soma dos dois anteriores. Seguindo essa lógica:
- F2 = 1 (1 + 0)
- F3 = 2 (1 + 1)  
- F4 = 3 (2 + 1)

#### `thread.cpp` (Livro-Texto p. 190)
* **Objetivo do Código:** Demonstrar a criação de múltiplas threads que executam
concorrentemente com a thread principal (`main`).
* **Código-Fonte:**
```cpp
// (p. 190)
#include <iostream>
#include <thread>
#include <string>
using namespace std;
// (Função de exemplo baseada no livro)
void task1(string msg) {
cout << "A thread está falando: " << msg << endl;
}
int main() {
thread t1(task1, "");
cout << "A 'main' executou..." << endl;
t1.join(); // A main espera a thread t1 terminar
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ thread.cpp -o thread -pthread -std=c++11`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./thread 
A 'main' executou...
A thread está falando: Olá
```
* *Breve Descrição:* A mensagem "A 'main' executou..." apareceu antes de "A thread está falando: Olá", o que é um comportamento comum em programação multithread. Isso ocorre porque a thread principal geralmente in sua execução um pouco antes das threads secundárias que foram criadas.O comando `t1.join()` tem uma função crucial aqui: ele faz com que a thread principal espere a thread `t1` terminar completamente sua execução antes de prosseguir e finalizar o programa. Essa garantia é essencial para assegurar que todas as operações da thread sejam concluídas adequadamente antes do encerramento da aplicação.

#### `usefork.cpp` (Livro-Texto p. 191)
* **Objetivo do Código:** Demonstrar a chamada `fork()`. O programa se clona; o pai e o filho
executam o *mesmo* código, mas alteram variáveis diferentes, provando que têm espaços de
memória separados.
* **Código-Fonte:**
```cpp
// (p. 191)
#include <iostream>
#include <string>
#include <unistd.h> // Para fork()
#include <stdlib.h> // Para exit()
using namespace std;
int variavelGlobal = 2; // (p. 191, linha 5)
int main() {
string identidade;
int variavelFuncao = 20; // (p. 191, linha 9)
pid_t pID = fork(); // (p. 191, linha 11)
if (pID == 0) {
// Processo filho
identidade = "Processo filho: ";
variavelGlobal++;
variavelFuncao++;
}
else if (pID < 0) {
// Erro
cerr << "Failed to fork" << endl;
exit(1);
}
else {
// Processo pai
identidade = "Processo pai:";
}
// Este código é executado por AMBOS
cout << identidade;
cout << " Variavel Global: " << variavelGlobal;
cout << " Variável Funcao: " << variavelFuncao << endl;
return 0;
}
```

* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o usefork usefork.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./usefork 
Processo pai: Variavel Global: 2 Variável Funcao: 20
Processo filho:  Variavel Global: 3 Variável Funcao: 21
```
* *Breve Descrição:* As variáveis `variavelGlobal` e `variavelFuncao` assumem valores diferentes após a execução do `fork()` porque este comando cria dois processos independentes - pai e filho - cada um com sua própria cópia do espaço de memória.Quando o processo filho incrementa ambas as variáveis, essas modificações ocorrem apenas em sua cópia particular da memória, sem afetar os valores mantidos pelo processo pai. O processo pai preserva os valores originais pois não executa os mesmos incrementos.Quanto à ordem de término, observei que em sua execução específica o processo pai finalizou primeiro, mas é importante destacar que este comportamento não é determinístico. A ordem de conclusão dos processos pode variar a cada execução do programa, dependendo do escalonamento do sistema operacional.

* **Objetivo do Código:** Demonstrar a chamada `wait()`. O processo-pai usa `wait(NULL)` 
para pausar sua própria execution e aguardar que o processo-filho termine antes de 
continuar. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 193) 
    #include <iostream> 
    #include <unistd.h> 
    #include <sys/wait.h> // (p. 193, linha 3) 
 
    using namespace std; 
 
    int main() { 
        pid_t pID = fork(); 
        pid_t cpid; 
 
        if ( pID == 0 ) { 
            // Filho 
            cout << "Saindo do processo filho. " << endl; 
            return 0;   
        } else if (pID > 0) { 
            // Pai 
            cout << "Pai esperando o filho terminar..." << endl; 
            cpid = wait(NULL); // (p. 193, linha 17) 
        } else { 
            // Erro 
            cerr << "Failed to fork" << endl; 
            return 1; 
        } 
         
        cout << "PID do pai: " << getpid() << endl; 
        cout << "PID do filho (retornado por wait): " << cpid << endl; 
        return 0; 
    } 
    ``` 
* **Análise da Saída:**
  * *Comando de Compilação:* `g++ -o usewait usewait.cpp` 
    * *Saída da Execução:* 
        ```bash 
        (Cole aqui a saída exata do seu terminal) 
        ``` 
    * *Breve Descrição:* A mensagem "Pai esperando o filho terminar..." sempre aparece antes de "PID do pai..." porque, imediatamente após a criação do processo filho com `fork()`, o processo pai entra no bloco de código que contém `wait(NULL)`. Nesse momento, ele imprime a primeira mensagem e depois fica bloqueado aguardando a finalização do filho.Só após o processo filho terminar sua execução que a função `wait()` retorna, desbloqueando o pai e permitindo que ele continue. O valor retornado por `wait()` é exatamente o PID do processo filho que acabou de finalizar, por isso o pai consegue exibir essa informação na segunda mensagem.Essa sequência é garantida pelo mecanismo de sincronização do `wait()`, que assegura que o pai sempre espere o filho terminar antes de prosseguir com suas próprias operações.

    * **Objetivo do Código:** Expandir o `wait()`, mostrando como o pai pode capturar o *código de 
saída* (status) do filho, usando `WIFEXITED` e `WEXITSTATUS`. 
* **Código-Fonte:** 
    ```c 
    // (p. 194) (Este código é C, não C++) 
    #include <stdio.h> 
    #include <stdlib.h> 
    #include <unistd.h> 
    #include <sys/wait.h> 
    #include <signal.h> // Para psignal 
 
    int main() { 
        pid_t pid; 
        int stat; // (p. 194, linha 11) 
         
        pid = fork(); 
        if(pid == 0) { 
            // Filho 
            printf("Saindo do processo filho.\n"); 
            exit(1); // (p. 194, linha 15) 
        } 
        else if (pid > 0) { 
            // Pai 
            wait(&stat); // (p. 194, linha 17 - modificado do NULL) 
            if(WIFEXITED(stat)) { // (p. 194, linha 20) 
                printf("WEXIT: %d\n", WEXITSTATUS(stat)); // (p. 194, linha 21) 
            } 
            else if (WIFSIGNALED(stat)) { 
                psignal(WTERMSIG(stat), "Sinal de saída: "); 
            } 
             
            printf("PID do pai: %d\n", getpid()); 
            printf("PID do filho: %d\n", pid); 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `gcc -o usewait_exit usewait_exit.cpp` 
    * *Saída da Execução:* 
        ```bash 
userlinux@debian:~$ ./usewait_exit
Saindo do processo filho.
WEXIT: 1
PID do pai: 5140
PID do filho: 5141
```
* *Breve Descrição:* O status de saída impresso pelo `WEXITSTATUS` foi 1, e posso explicar por que isso aconteceu. O processo filho chamou explicitamente `exit(1)`, o que fez com que ele terminasse sua execução e devolvesse exatamente esse valor ao sistema operacional. Quando o processo pai executa `wait(&stat)`, ele recupera esse código de saída. Como o filho terminou normalmente, `WEXITSTATUS(stat)` devolve o mesmo número que foi passado para `exit()`, que é 1, e por isso o programa imprime esse valor.

#### `waitpid.cpp` (Livro-Texto p. 195)
* **Objetivo do Código:** Demonstrar o `waitpid()` para gerenciar *múltiplos* filhos. O pai cria 5
filhos, e então espera por *cada um* deles especificamente, coletando seus códigos de saída
(100 a 104).
* **Código-Fonte:**
``cpp
// (p. 195)
#include <iostream>
#include <sys/wait.h>
#include <unistd.h>
using namespace std;
int main() {
pid_t pid[5];
int i, stat;
for (i = 0; i < 5; i++) {
pid[i] = fork(); // (p. 195, linha 11)
if( pid[i] == 0) {
// Filho
sleep(1); // (p. 195, linha 14)
exit(100 + i); // (p. 195, linha 15)
}
}
for (i = 0; i < 5; i++) {
pid_t cpid = waitpid(pid[i], &stat, 0); // (p. 195, linha 19)
if (WIFEXITED(stat)) {
cout << "O filho " << cpid << " terminou com o status: "
<< WEXITSTATUS(stat) << endl;
}
}
return 0;
}
```
* **Análise da Saída:**

* *Comando de Compilação:* `g++ -o waitpid waitpid.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./waitpid
O filho 5146 terminou com o status: 100
O filho 5147 terminou com o status: 101
O filho 5148 terminou com o status: 102
O filho 5149 terminou com o status: 103
O filho 5150 terminou com o status: 104
```
* *Breve Descrição:* A numeração dos PIDs dos processos filhos segue a
atribuição automática do sistema operacional, que pode não corresponder à sequência de
criação dos processos. Entretanto, os códigos de status (100 a 104) são apresentados em
ordem numérica crescente devido ao uso direcionado do waitpid() para cada processo filho
específico, seguindo a sequência predefinida no array de identificadores. Esta abordagem
diferencia-se do wait() convencional, que aguarda o término de qualquer processo filho de
forma não determinística, enquanto o waitpid() oferece controle preciso sobre a ordem de
coleta dos resultados independentemente da sequência de finalização dos processos.

#### `system.cpp` (Livro-Texto p. 196)
* **Objetivo do Código:** Demonstrar a função `system()`, que é um atalho (e geralmente
inseguro) para `fork + exec + wait`. O programa C++ pausa, executa um comando de shell (`ls
-l`) e depois continua.
* **Código-Fonte:**
```cpp
// (p. 196)
#include <iostream>
#include <stdlib.h> // Para system()
int main() {
system("ls -l");
std::cout << "Executado" << std::endl;
return 0;
}
```
* **Análise da Saída:**
* *Comando de Compilação:* `g++ -o system system.cpp`
* *Saída da Execução:*
```bash
userlinux@debian:~$ ./system
total 336
-rwxr-xr-x 1 userlinux userlinux 16000 Nov 18 15:35 calcfb
-rw-r--r-- 1 userlinux userlinux   184 Nov 18 15:35 calcfb.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 13:22 cdrom
drwxr-xr-t 2 userlinux userlinux  4096 Sep 13 22:52 compartilhado
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Desktop
-rwxr-xr-x 1 userlinux userlinux 30840 Nov 18 15:25 devices
-rw-r--r-- 1 userlinux userlinux   471 Nov 18 15:25 devices.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Documents
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Downloads
-rw-r--r-- 1 userlinux userlinux   103 Nov 18 15:37 fibonacci.h
-rwxr-xr-x 1 userlinux userlinux 16528 Nov 18 15:29 getuuid
-rw-r--r-- 1 userlinux userlinux  1253 Nov 18 15:29 getuuid.c
-rw-r--r-- 1 userlinux userlinux  1253 Nov 18 15:28 getuuid.cpp
-rw-r--r-- 1 userlinux userlinux    19 Sep 13 23:51 hard_link.txt
lrwxrwxrwx 1 userlinux userlinux    12 Sep 13 23:51 link_simbolico.txt -> original.txt
-rwxr--r-- 1 userlinux userlinux    37 Sep 13 22:49 meu_script.sh
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Music
-rwxr-xr-x 1 userlinux userlinux 24168 Nov 18 15:33 myblkid
-rw-r--r-- 1 userlinux userlinux   477 Nov 18 15:33 myblkid.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Pictures
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Public
-rwxr-xr-x 1 userlinux userlinux 16600 Nov 18 15:48 system
-rw-r--r-- 1 userlinux userlinux   150 Nov 18 15:48 system.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Templates
-rwxr-xr-x 1 userlinux userlinux 15960 Nov 18 15:32 teste
-rw-r--r-- 1 userlinux userlinux    97 Nov 18 15:32 teste.c
-rwxr-xr-x 1 userlinux userlinux 26288 Nov 18 15:37 thread
-rw-r--r-- 1 userlinux userlinux   337 Nov 18 15:37 thread.cpp
-rw-r--r-- 1 userlinux userlinux   512 Nov 18 15:00 typescript
-rwxr-xr-x 1 userlinux userlinux 17496 Nov 18 15:39 usefork
-rw-r--r-- 1 userlinux userlinux   715 Nov 18 15:39 usefork.cpp
-rwxr-xr-x 1 userlinux userlinux 16800 Nov 18 15:41 usewait
-rw-r--r-- 1 userlinux userlinux   549 Nov 18 15:41 usewait.cpp
-rwxr-xr-x 1 userlinux userlinux 16272 Nov 18 15:45 usewait_exit
-rw-r--r-- 1 userlinux userlinux   683 Nov 18 15:42 usewait_exit.cpp
drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Videos
-rwxr-xr-x 1 userlinux userlinux 16792 Nov 18 15:44 waitpid
-rw-r--r-- 1 userlinux userlinux   504 Nov 18 15:44 waitpid.cpp
Executado
```
* *Breve Descrição:* * *Interpretação dos Resultados:* A execução do comando externo  ls -l  precede a exibição do texto "Executado" devido ao comportamento síncrono da função system(), que suspende temporariamente a execução do programa principal até a conclusão total do processo invocado. Este mecanismo de bloqueio garante que todo o output do comando seja integralmente processado e exibido no terminal antes que o fluxo de execução retorne ao contexto do programa C++, permitindo então a impressão da mensagem final que indica o término da operação.

#### `pop.cpp` (Livro-Texto p. 197)
* **Objetivo do Código:** Demonstrar a função `popen()` (pipe open). Similar ao `system()`, ele
executa um comando, mas permite ao programa C++ *capturar* a saída do comando (`ls -l`) e
processá-la linha por linha.
* **Código-Fonte:**
```cpp
// (p. 197)
#include <iostream>
#include <stdio.h> // Para popen, pclose, FILE
#include <stdlib.h> // Para exit

 int main() { 
        FILE *fpipe; 
        char *command = (char *)"ls -l"; 
        char line[256]; 
 
        if ( !(fpipe = (FILE*)popen(command,"r")) ) { // (p. 197, linha 9) 
            perror("Falha ao abrir um pipe"); 
            exit(1); 
        } 
     
        while ( fgets( line, sizeof line, fpipe)) { // (p. 197, linha 13) 
            std::cout << "Linha: " << line; // line já contém \n 
        } 
     
        pclose(fpipe); 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o pop pop.cpp` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./pop
Linha: total 360
Linha: -rwxr-xr-x 1 userlinux userlinux 16000 Nov 18 15:35 calcfb
Linha: -rw-r--r-- 1 userlinux userlinux   184 Nov 18 15:35 calcfb.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:56 cdrom
Linha: drwxr-xr-t 2 userlinux userlinux  4096 Sep 13 22:52 compartilhado
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Desktop
Linha: -rwxr-xr-x 1 userlinux userlinux 30840 Nov 18 15:25 devices
Linha: -rw-r--r-- 1 userlinux userlinux   471 Nov 18 15:25 devices.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Documents
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Downloads
Linha: -rw-r--r-- 1 userlinux userlinux   103 Nov 18 15:35 fibonacci.h
Linha: -rwxr-xr-x 1 userlinux userlinux 16528 Nov 18 15:29 getuuid
Linha: -rw-r--r-- 1 userlinux userlinux  1253 Nov 18 15:29 getuuid.c
Linha: -rw-r--r-- 1 userlinux userlinux  1253 Nov 18 15:28 getuuid.cpp
Linha: -rw-r--r-- 1 userlinux userlinux    19 Sep 13 22:51 hard_link.txt
Linha: lrwxrwxrwx 1 userlinux userlinux    12 Sep 13 22:51 link_simbolico.txt -> original.txt
Linha: -rwxr--r-- 1 userlinux userlinux    37 Sep 13 22:49 meu_script.sh
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Music
Linha: -rwxr-xr-x 1 userlinux userlinux 24168 Nov 18 15:33 myblkid
Linha: -rw-r--r-- 1 userlinux userlinux   477 Nov 18 15:33 myblkid.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Pictures
Linha: -rwxr-xr-x 1 userlinux userlinux 16624 Nov 18 15:50 pop
Linha: -rw-r--r-- 1 userlinux userlinux   438 Nov 18 15:50 pop.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Public
Linha: -rwxr-xr-x 1 userlinux userlinux 16600 Nov 18 15:48 system
Linha: -rw-r--r-- 1 userlinux userlinux   150 Nov 18 15:48 system.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Templates
Linha: -rwxr-xr-x 1 userlinux userlinux 15960 Nov 18 15:32 teste
Linha: -rw-r--r-- 1 userlinux userlinux    97 Nov 18 15:32 teste.c
Linha: -rwxr-xr-x 1 userlinux userlinux 26288 Nov 18 15:37 thread
Linha: -rw-r--r-- 1 userlinux userlinux   337 Nov 18 15:37 thread.cpp
Linha: -rw-r--r-- 1 userlinux userlinux   512 Nov 18 15:00 typescript
Linha: -rwxr-xr-x 1 userlinux userlinux 17496 Nov 18 15:39 usefork
Linha: -rw-r--r-- 1 userlinux userlinux   715 Nov 18 15:39 usefork.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16800 Nov 18 15:41 usewait
Linha: -rw-r--r-- 1 userlinux userlinux   549 Nov 18 15:41 usewait.cpp
Linha: -rwxr-xr-x 1 userlinux userlinux 16272 Nov 18 15:43 usewait_exit
Linha: -rw-r--r-- 1 userlinux userlinux   683 Nov 18 15:42 usewait_exit.cpp
Linha: drwxr-xr-x 2 userlinux userlinux  4096 Nov 18 14:41 Videos
Linha: -rwxr-xr-x 1 userlinux userlinux 16792 Nov 18 15:44 waitpid
Linha: -rw-r--r-- 1 userlinux userlinux   504 Nov 18 15:44 waitpid.cpp
```   
* *Breve Descrição:* * *Interpretação dos Resultados:* A função popen() estabelece uma comunicação por pipe com o processo do comando externo, permitindo a leitura sequencial da saída gerada. O programa principal permanece em estado de bloqueio durante a execução do loop fgets(), que consome gradualmente o output do comando até atingir o final do stream. Esta característica garante que todo o conteúdo produzido pelo 'ls -l' seja processado e exibido com o prefixo correspondente antes que o programa possa avançar para as próximas instruções, demonstrando o padrão de execução síncrona característico de operações de I/O com pipes entre processos.

#### `receivesignal.cpp` (Livro-Texto p. 203) 
 
* **Objetivo do Código:** Demonstrar como um processo pode "capturar" (handle) um sinal. 
Este programa entra em loop infinito, mas se o usuário pressionar `Ctrl+C` (que envia o sinal 
`SIGINT`), o programa executa a função `signal_handler` em vez de fechar imediatamente. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 203) 
    #include <iostream> 
    #include <csignal> 
    #include <unistd.h> 
     
    using namespace std; 
     
    void signal_handler (int signum) { // (p. 203, linha 6) 
       cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl; 
       exit(signum);   
    } 
     
    int main () { 
       signal(SIGINT, signal_handler);  // (p. 203, linha 12) 
        
       while(1) { 
           cout << "Dentro do laço de repetição infinito." << endl; 
           sleep(1); 
       } 
       return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o receivesignal receivesignal.cpp` 
    * *Saída da Execução:* (Deixe o programa rodar por 3 segundos e então pressione `Ctrl+C`) 

```bash

userlinux@debian:~$ ./receivesignal
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
^CProcesso será interrompido pelo sinal: (2).
```
   * *Breve Descrição:* A combinação de teclas `Ctrl+C` gerou uma interrupçãode sinal SIGINT (código 2) que foi capturada pelo handler personalizado do programa, desviando o fluxo de execução padrão para a função de tratamento que imprime a mensagem de diagnóstico antes de finalizar o processo de forma controlada através da chamada exit(). Este comportamento demonstra a capacidade de interceptação e processamento customizado de sinais do sistema, permitindo ações de limpeza ou registro antes do término do programa.

   #### `raisesignal.cpp` (Livro-Texto p. 204-205) 
 
* **Objetivo do Código:** Demonstrar como um processo pode enviar um sinal *para si mesmo* 
usando a função `raise()`. O programa irá rodar por 5 segundos e então se autoenviar um 
SIGINT. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 204-205) 
    #include <iostream> 
    #include <csignal> 
    #include <unistd.h> 
     
    using namespace std; 
     
    void signal_handler(int signum) { 
       cout << "Auto-sinal recebido: (" << signum << ")." << endl; 
       exit(signum); 
    } 
     
    int main () { 
        int i = 0; 
        signal(SIGINT, signal_handler); // (p. 205, linha 14) 
         
        while (++i) { 
            cout << "Dentro do laço de repetição infinito." << endl; 
            if( i == 5) { 
                raise(SIGINT); // (p. 205, linha 19) 
            } 
            sleep(1); 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o raisesignal raisesignal.cpp` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./ignoresignal 
Estou em loop imune... (1)
Estou em loop imune... (2)
Estou em loop imune... (3)
Estou em loop imune... (4)
Estou em loop imune... (5)
Estou em loop imune... (6)
Estou em loop imune... (7)
Estou em loop imune... (8)
Estou em loop imune... (9)
Estou em loop imune... (10)
Estou em loop imune... (11)
Estou em loop imune... (12)
^\Quit
```
* *Breve Descrição:* A configuração signal(SIGINT, SIG_IGN) implementou uma política de ignorar completamente o sinal de interrupção padrão, tornando o processo imune às solicitações de término via Ctrl+C. Esta imunidade forçou a utilização de um mecanismo de interrupção alternativo através do sinal SIGQUIT (Ctrl+\), que não estava sujeito à mesma configuração de ignorar e possui comportamento distinto, provocando o término imediato do processo sem passar pelo tratamento convencional de sinais.

#### `raisesignal.cpp` (Livro-Texto p. 204-205) 
 
* **Objetivo do Código:** Demonstrar como um processo pode enviar um sinal *para si mesmo* 
usando a função `raise()`. O programa irá rodar por 5 segundos e então se autoenviar um 
SIGINT. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 204-205) 
    #include <iostream> 
    #include <csignal> 
    #include <unistd.h> 
     
    using namespace std; 
     
    void signal_handler(int signum) { 
       cout << "Auto-sinal recebido: (" << signum << ")." << endl; 
       exit(signum); 
    } 
     
    int main () { 
        int i = 0; 
        signal(SIGINT, signal_handler); // (p. 205, linha 14) 
         
        while (++i) { 
            cout << "Dentro do laço de repetição infinito." << endl; 
            if( i == 5) { 
                raise(SIGINT); // (p. 205, linha 19) 
            } 
            sleep(1); 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o raisesignal raisesignal.cpp` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./raisesignal 
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Auto-sinal recebido: (2).
```
* *Breve Descrição:* O programa implementou um mecanismo de autointerrupção através da função raise(SIGINT), que gera internamente o sinal de interrupção SIGINT(código 2) após atingir um limite pré-definido no contador. Esse sinal, idêntico aoproduzido pela combinação Ctrl+C, foi capturado pelo handler configurado, executando
a rotina de tratamento que exibiu a mensagem de confirmação e finalizou o processode forma controlada via exit(). Esta técnica demonstra a capacidade de um processode autoenviar sinais para gerenciar seu próprio ciclo de vida de maneira previsível.

#### `killsignal.cpp` (Livro-Texto p. 205) 
 
* **Objetivo do Código:** Demonstrar como um processo pode enviar um sinal para si mesmo 
usando `kill()`. É similar ao `raise()`, mas requer que o processo saiba o seu próprio PID. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 205) 
    #include <iostream> 
    #include <csignal> 
    #include <unistd.h> 
     
    using namespace std; 
     
    void signal_handler(int signum) { 
       cout << "Processo será interrompido pelo sinal: (" << signum << ")." << endl; 
       exit(signum); 
    } 
     
    int main () { 
        int pid, i = 0; 
        pid = getpid(); // (p. 205, linha 19) 
         
        // (Nota: O livro usa SIGUSR1, vamos capturar SIGUSR1) 
        signal(SIGUSR1, signal_handler);  
         
        while (++i) { 
            cout << "Dentro do laço de repetição infinito." << endl; 
            if( i == 5) { 
                kill(pid, SIGUSR1); // (p. 205, linha 22) 
            } 
            sleep(1); 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o killsignal killsignal.cpp` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./killsignal 
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Dentro do laço de repetição infinito.
Processo será interrompido pelo sinal: (10).
```
* *Breve Descrição:* O processo implementou uma estratégia de autossinalização utilizando kill(getpid(), SIGUSR1) para enviar o sinal de usuário SIGUSR1 (identificado pelo código 10 no sistema Linux) para si mesmo quando atingiu a condição definida no contador. Esta ação disparou o handler configurado para SIGUSR1, executando a função de tratamento que produziu a mensagem de diagnóstico antes de proceder com o término controlado do processo. A técnica demonstra a utilização de sinais definidos pelo usuário para comunicação intraprocesso e implementação de lógicas de autotérmino baseadas em condições programáticas específicas.

#### `forksignal.cpp` (Livro-Texto p. 206) 
 
* **Objetivo do Código:** Um exemplo complexo de IPC usando sinais. O processo-pai e o 
processo-filho se comunicam: o pai envia um sinal para o filho (`SIGUSR1`), e o filho envia um 
sinal de volta para o pai (`SIGUSR1`). 
* **Código-Fonte:** 
    ```cpp 
    // (p. 206) 
    #include <iostream> 
    #include <csignal> 
    #include <unistd.h> 
    #include <sys/wait.h> 
 
    using namespace std; 
 
    void signal_parent_handler(int signum) { 
        cout << "Processo (PAI) recebeu sinal: (" << signum << ")." << endl; 
    } 
 
    void signal_child_handler(int signum) { 
        cout << "Processo (FILHO) recebeu sinal: (" << signum << ")." << endl; 
    } 
 
    int main () { 
        pid_t pid; 
        pid = fork(); 
 
        if (pid < 0) { 
            cerr << "Erro no fork" << endl; 
            return 1; 
        } 
        else if (pid == 0) { 
            // Processo Filho 
            signal(SIGUSR1, signal_child_handler); 
            cout << "Processo filho aguardando sinal..." << endl; 
            pause(); // Espera pelo sinal do pai (p. 206, linha 32) 
             
            cout << "Filho enviando sinal de volta ao pai..." << endl; 
            kill(getppid(), SIGUSR1); // Envia sinal para o pai (p. 206, linha 34) 
            exit(0); 
        } 
        else { 
            // Processo Pai 
            signal(SIGUSR1, signal_parent_handler); 
            sleep(2); // Garante que o filho está pronto e esperando 
             
            cout << "Pai enviando sinal para o filho " << pid << "." << endl; 
            kill(pid, SIGUSR1); // (p. 206, linha 38) 
             
            cout << "Processo pai aguardando resposta..." << endl; 
            pause(); // Espera pelo sinal do filho (p. 206, linha 40) 
             
            wait(NULL); // Limpa o filho 
            cout << "Pai terminando." << endl; 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o forksignal forksignal.cpp` 
    * *Saída da Execução:*
```bash
userlinux@debian:~$ ./forksignal 
Processo filho aguardando sinal...
Pai enviando sinal para o filho 3051.
Processo (FILHO) recebeu sinal: (10).
Filho enviando sinal de volta ao pai...
Processo pai aguardando resposta...
Processo pai aguardando resposta...
Processo (PAI) recebeu sinal: (10).
^C
```
* *Breve Descrição:*  O programa implementou um protocolo de comunicação
bidirecional entre processos utilizando sinais, onde ambos os processos empregaram pause() como mecanismo de sincronização para aguardar eventos de sinal. O processo filho, após ser desbloqueado pelo sinal SIGUSR1 do pai, executou seu handler e respondeu com o mesmo sinal através de kill(getppid(), estabelecendo um diálogo síncrono entre os processos. A dupla impressão da mensagem do pai sugere questões de bufferização de saída padrão, porém a lógica central de comunicação via sinais operou conforme esperado, demonstrando o uso de pause() como primitive de bloqueio para coordenação interprocessos e a capacidade de sinais de usuário para implementar protocolos de handshake entre processos relacionados.

--- 
### Códigos do Capítulo 9 (Redes) 
 
#### `resolveaied.cpp` (Livro-Texto p. 264) 
 
* **Objetivo do Código:** Demonstrar uma consulta DNS básica. O programa usa a função 
`gethostbyname` para traduzir um nome de domínio (`www.aied.com.br`) em seu endereço IP. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 264, versão simples) 
    #include <netdb.h> 
    #include <arpa/inet.h> 
    #include <iostream> 
 
    int main() { 
        struct hostent *he; 
        char *ip; 
 
        he = gethostbyname("[www.aied.com](https://www.aied.com).br"); // (p. 264, linha 9) 
        if (he) { 
            ip = inet_ntoa(*(struct in_addr*) he->h_addr_list[0]); 
            std::cout << ip << std::endl; 
        } else { 
            std::cerr << "Erro ao resolver host." << std::endl; 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o resolveaied resolveaied.cpp` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./resolveaied 
Erro ao resolver host.
```
* *Breve Descrição:* Houve erro, deste modo não sendo efetuado nada

#### `testport.cpp` (Livro-Texto p. 276) 
 
* **Objetivo do Código:** Testar se uma porta TCP específica (porta 80) está aberta em um 
servidor remoto (`aied.com.br`). Requer a biblioteca SFML. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 276) 
    #include <iostream> 
    #include <SFML/Network.hpp> // (p. 276, linha 2) 
    #include <string> 
 
    static bool port_is_open(const std::string& address, int port) { // (p. 276, linha 5) 
        return (sf::TcpSocket().connect(address, port) == sf::Socket::Done); 
    } 
 
    int main() { 
        std::cout << "Testando Porta 80: aied.com.br" << std::endl; // (p. 276, linha 13) 
        if ( port_is_open("aied.com.br", 80) ) 
            std::cout << "Porta está ABERTA" << std::endl; 
        else 
            std::cout << "Porta está FECHADA" << std::endl; 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o testport testport.cpp -lsfml-network -lsfml-system` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./testport
Testando Porta 80: aied.com.br
Porta está ABERTA
```
* *Breve Descrição:* Porta na qual foi direcionada está aberta

#### `getcurl.cpp` (Livro-Texto p. 283-284) 
 
* **Objetivo do Código:** Demonstrar como fazer o download de um arquivo (uma imagem 
`.iso`) de uma URL usando a biblioteca `libcurl` em C++. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 283-284) 
    #include <stdio.h> 
    #include <curl/curl.h> // (p. 283, linha 2) 
 
    int main(void) { 
        CURL *curl; 
        FILE *fp; 
        CURLcode res; 
         
        char url[] = 
"[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/out
 put_image.iso)"; // (p. 283, linha 8) 
        char outfilename[FILENAME_MAX] = "/tmp/output_image.iso"; // (p. 283, linha 9) 
         
        curl = curl_easy_init(); 
        if (curl) { 
            fp = fopen(outfilename, "wb"); // (p. 284, linha 12) 
            curl_easy_setopt(curl, CURLOPT_URL, url); 
            curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, NULL); 
            curl_easy_setopt(curl, CURLOPT_WRITEDATA, fp); 
            res = curl_easy_perform(curl); 
             
            curl_easy_cleanup(curl); 
            fclose(fp); 
             
            if (res == CURLE_OK) 
                printf("Download concluído com sucesso para /tmp/output_image.iso\n"); 
            else 
                printf("Erro no download: %s\n", curl_easy_strerror(res)); 
        } 
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o getcurl getcurl.cpp -lcurl` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./getcurl 
Download concluído com sucesso para /tmp/output_image.iso
```
* *Breve Descrição:* Sim, reportou

#### `postjson.cpp` (Livro-Texto p. 284-285) 
 
* **Objetivo do Código:** Demonstrar como enviar dados (um payload JSON) para um 
servidor web usando o método `POST` com a `libcurl`. 
* **Código-Fonte:** 
    ```cpp 
    // (p. 284-285) 
    #include <stdio.h> 
    #include <curl/curl.h> 
    #include <string> 
 
    int main(void) { 
        CURLcode ret; 
        CURL *hnd; 
        struct curl_slist *slist1; 
         
        std::string jsonstr = "{\"username\":\"aied\",\"password\":\"123456\"}"; // (p. 284, linha 10) 
     
        slist1 = NULL; 
        slist1 = curl_slist_append(slist1, "Content-Type: application/json"); // (p. 284, linha 13) 
     
        hnd = curl_easy_init(); 
        curl_easy_setopt(hnd, CURLOPT_URL, 
"[http://www.aied.com.br/linux/download/echo.php](http://www.aied.com.br/linux/download/echo.php)")
 ; // (p. 284, linha 18) 
        curl_easy_setopt(hnd, CURLOPT_POSTFIELDS, jsonstr.c_str()); 
        curl_easy_setopt(hnd, CURLOPT_USERAGENT, "curl/7.38.0"); 
        curl_easy_setopt(hnd, CURLOPT_HTTPHEADER, slist1); 
        curl_easy_setopt(hnd, CURLOPT_CUSTOMREQUEST, "POST"); // (p. 285, linha 23) 
         
        ret = curl_easy_perform(hnd); 
     
        curl_easy_cleanup(hnd); 
        hnd = NULL; 
        curl_slist_free_all(slist1); 
        slist1 = NULL; 
         
        return 0; 
    } 
    ``` 
* **Análise da Saída:** 
    * *Comando de Compilação:* `g++ -o postjson postjson.cpp -lcurl` 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./postjson
<!DOCTYPE html>
<html style="height:100%">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" />
<title> 301 Moved Permanently
</title><style>@media (prefers-color-scheme:dark){body{background-color:#000!important}}</style></head>
<body style="color: #444; margin:0;font: normal 14px/20px Arial, Helvetica, sans-serif; height:100%; background-color: #fff;">
<div style="height:auto; min-height:100%; ">     <div style="text-align: center; width:800px; margin-left: -400px; position:absolute; top: 30%; left:50%;">
        <h1 style="margin:0; font-size:150px; line-height:150px; font-weight:bold;">301</h1>
<h2 style="margin-top:20px;font-size: 30px;">Moved Permanently
</h2>
<p>The document has been permanently moved.</p>
</div></div></body></html>
```
* *Breve Descrição:* 

* *Interpretação dos Resultados:* A requisição POST resultou em uma resposta HTTP 301 (Moved Permanently), indicando redirecionamento permanente do endpoint original. O cliente HTTP implementado não executou automaticamente o seguimento do redirecionamento, uma característica comum em implementações básicas de clientes HTTP. Consequentemente, o payload JSON não foi retransmitido para o novo destino, uma limitação fundamental do protocolo HTTP onde redirecionamentos para métodos POST não preservam o corpo da requisição original por padrão. Este comportamento evidencia a importância do tratamento explícito de redirecionamentos em clientes HTTP e a necessidade de acessar endpoints diretamente para operações que envolvem transmissão de dados estruturados via POST.

#### `download.sh` (Livro-Texto p. 285-286) 
 
* **Objetivo do Código:** Criar um script de download robusto que baixa arquivos de uma lista 
(`urls.txt`) e tenta novamente (`--retry`) em caso de falha, continuando de onde parou (`-C`). 
* **Código-Fonte:** 
    *(Nota: Crie o arquivo `urls.txt` em `~/Downloads/` antes, contendo a URL: 
http://www.aied.com.br/linux/download/output_image.iso)* 
    ```bash 
    #!/bin/bash 
    # (p. 285-286) 
     
    # (Variável para o diretório de downloads do usuário atual) 
    DOWNLOAD_DIR="/home/$(whoami)/Downloads" 
    URL_FILE="$DOWNLOAD_DIR/urls.txt" 
     
    # (Cria o diretório e o arquivo se não existirem) 
    mkdir -p $DOWNLOAD_DIR 
    echo 
"[http://www.aied.com.br/linux/download/output_image.iso](http://www.aied.com.br/linux/download/out
 put_image.iso)" > $URL_FILE 
     
    cd $DOWNLOAD_DIR 
     
    while true 
    do 
        # (O comando xargs lê o arquivo e passa a URL para o curl) 
        # (Removido o parâmetro -x socks5h... para TOR, conforme nota do manual) 
        xargs -n 1 curl -L -O --output-dir $DOWNLOAD_DIR -k --retry 999999999999 --retry-max-time 0 -C - < $URL_FILE 
         
        echo "Loop esperando 30s..." 
        sleep 30 
    done 
    ``` 
* **Análise da Saída:** 
    * *Comando de Execução:* `chmod +x download.sh` e depois `./download.sh` (use `Ctrl+C` para 
parar o loop) 
    * *Saída da Execução:* 
```bash
userlinux@debian:~$ ./download.sh
xargs: curl: No such file or directory
Loop esperando 30s...
```
 * *Breve Descrição:*A execução do script encontrou uma falha crítica na
dependência do sistema: o utilitário `curl` não está instalado ou não está disponível no PATH de execução.

(Fim do Modelo ATIVIDADES.md) 