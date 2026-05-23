##Demonstração de Caso de Uso

 - Observações:
   - Para que o código rode, é necessário que o Java 17+ esteja instalado. Segue linhas de comando para que o código rode no codespace do github:
     - Atualização do java

       sudo apt-get update

       sudo apt-get install -y openjdk-17-jdk

       export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64

       export PATH=$JAVA_HOME/bin:$PATH

     - Compilação e execução:

       mkdir -p out

       find src -name "*.java" > fontes.txt

       javac --release 17 -d out @fontes.txt

       java -cp out br.com.feiranossa.Main

 - Link do vídeo: https://youtu.be/d0UuwyaFQXg