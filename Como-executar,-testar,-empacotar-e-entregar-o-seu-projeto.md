# Baixar o código 
### [Acessar o link para download ](https://github.com/washingtonos/api_uol_test)

1. Apenas fazer o download do zip do projeto
![download-zip-url](https://i.imgur.com/6HWy6eT.jpg)

2. Ter o git instalado e fazer o clone do projeto
![Copiar link e fazer clone](https://i.imgur.com/BX54TCg.jpg)

# (1) Executando o Projeto

1. mvn install 
![mvn install](https://i.imgur.com/mMV1xUm.png)

# (2) Testar aplicação 

2. java -jar target/uol-0.0.1-SNAPSHOT.jar ou mvn spring-boot:run (assim você pode executar o projeto local e acessar em http://localhost:8080/swagger-ui.html )

**Ao executar local a API de Geolocalização não ira encontrar informações, pela utilização de um IP LOCAL**
![java_jar](https://i.imgur.com/vfdTsSH.png)
![local](https://i.imgur.com/ykGakVH.jpg)

# (3) Empacotar e entregar o seu projeto

3. Ao rodar o comando anterior (1) mvn install será gerado uma pasta target na raiz do seu projeto contendo os jar pode zipar e fazer o deploy em qualquer servidor por exemplo WebLogic.
![target](https://i.imgur.com/5X4Ybp5.png)
![uol_jar](https://i.imgur.com/1rj1DJL.png)
