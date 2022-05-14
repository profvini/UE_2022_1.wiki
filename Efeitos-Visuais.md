Criando Efeitos Visuais para jogos na Unreal Engine 5

1. God rays

Os Godrays são efeitos visuais que ocorrem em áreas densas, onde os raios de luz se tornam visíveis e criam um efeito visual muito bonito de se ver.

![image](https://user-images.githubusercontent.com/89395431/168406373-01ccb174-ecf2-44c8-9fab-c3f6320b98a6.png)
Para criá-los, siga esse passo a passo:
No Menu Window, abra a barra Environment Light Mixer.

![image](https://user-images.githubusercontent.com/89395431/168406414-1a8fe31d-040d-4ac1-b02b-c18b77f185d8.png)

Altere a configuração Minimal para Normal

![image](https://user-images.githubusercontent.com/89395431/168406504-783d1468-d5fb-4f73-8ec3-b53f05756901.png)

Agora você precisa criar alguns elementos para a sua cena.

![image](https://user-images.githubusercontent.com/89395431/168406561-2fc07900-9dc8-47ee-97e2-abf443a6c9b2.png)

Agora faremos algumas alterações em alguns desses elementos:
 1. Em Sky Light, ative o Real Time Capture.
 2. Em Directional Light, ative o Light Shaft Occlusion.
 3. Em Exponential Height Fog, ative o Volumetric Fog, depois aumente a Fog Density para o máximo.
![image](https://user-images.githubusercontent.com/89395431/168406594-19835ddd-713b-4052-a886-d9d3995bf6ab.png) 
![image](https://user-images.githubusercontent.com/89395431/168406645-dddc0a96-6505-4b94-8c25-772d5824c4c3.png)
![image](https://user-images.githubusercontent.com/89395431/168406693-4bcd8d7f-de70-43a2-9bab-323517a44d91.png)
![image](https://user-images.githubusercontent.com/89395431/168406734-7764bf8b-0dcc-4fae-bba3-8c151ff327e7.png)

Agora, apertando Ctrl+L, você consegue mudar a fonte de luz e observar o efeito do Godray. Mas, se você quiser deixar o efeito ainda mais evidente, apesar de tornar o processo mais pesado, você pode ativar o Light Shaft Bloom em Directional Light.

![image](https://user-images.githubusercontent.com/89395431/168406786-4a66a020-0ede-49c1-a5fd-f6ca86f0e3ac.png)

E agora sim o efeito está bem demarcado e visível.

 2. Névoa 

A névoa é um efeito visual que pode agregar muito no visual de uma cena, aqui estará um guia de como criar uma núvem de névoa que se movimenta, e que o jogador pode caminhar sobre.

![image](https://user-images.githubusercontent.com/89395431/168406873-8a4447a1-acac-46bc-b117-001696f570cd.png)


Primeiro você precisa criar um material novo, que será a névoa.

![image](https://user-images.githubusercontent.com/89395431/168406884-9c54bb0f-1917-4172-a57c-a9943e02356a.png)

Abra-o, e aqui você irá criar um cálculo para definir as propriedades da névoa, assim como parâmetros para poder modificá-la para encaixar melhor na sua cena. Mas antes disso, no Material, troque o Material Domain para Volume, e o Blend Mode para Additive.

![image](https://user-images.githubusercontent.com/89395431/168406939-c093ed36-9f0c-484e-85b3-f5f68af05018.png)

Agora siga esses passos:
 - Criar um Absolute World Position, puxar um node e Transform Position, conecta isso num Subtract.
 - Criar um Object Local Bounds, conecta o mínimo dele no B do Subtract.
 - Puxar um node do Subtract para criar um Divide.
 - Conectar Local Bounds Size (do Object Local Bounds) no B do Divide.
 - Puxar um node do Divide e Distance, pruxa um node do B desse Distance e Constant (valor 0.5).
 - Criar um Multiply, conectar o Distance nele, puxar um node do B desse Multiply e Constant (valor 2.0).
 - Puxar um node do Multiply e OneMinus, Criar um Multiply e conectar o OneMinus nele.
 - Conectar o Multiply no Extinction.
 - Criar um Parameter e chamar de Opacity (valor 0.5) e conecta no B do Multiply.

A sua Blueprint deve ficar dessa forma:

![image](https://user-images.githubusercontent.com/89395431/168407054-f3d15a39-a8a5-4df8-a968-d3348fb5ef3a.png)

Agora crie um Vetor de Parâmetros e chamar de Fog Color. defina a cor como Branca e conecte o primeiro node dele no Albedo.

![image](https://user-images.githubusercontent.com/89395431/168407114-c3545b14-e002-47ee-bd94-855935a43e84.png)

Salve, e você terá concluído a primeira parte do guia, que foi criar a névoa.
Para colocar a névoa na cena, você precisa criar um cubo, posicioná-lo na área que a névoa ocupará, criar um Material Instance do Material da névoa, e colocá-lo no cubo.

![image](https://user-images.githubusercontent.com/89395431/168407157-34cc63e2-f371-44ae-81c6-60e4d4a8431f.png)

Você poderá mexer no parâmetro da opacidade e na cor para modificar a névoa.

![image](https://user-images.githubusercontent.com/89395431/168407171-a959dab9-0f89-4500-b9b7-e5173d1f30b3.png)
![image](https://user-images.githubusercontent.com/89395431/168407256-ff5a1656-05cd-4070-a778-6a4fdb1e4880.png)


Mas agora iremos adicionar movimento para a névoa, para torná-la mais realista. 
Siga esses passos:
 - Criar um Absolute World Position, uxar um node e Component Mask.
 - Criar um Multiply e conectar o Component Mask nele.
 - Criar um Parameter e chamar de MaskSize (valor 0.001).
 - Criar um Divide, conectar o MaskSize nele, puxar um Node do B desse Divide e Constant (valor 100), conectar ele no B do Multiply.
 - Criar um Panner e conectar o Multiply nele.
 - Criar 2 Parameters e chamar um de Speed X e outro de Speed Y.
 - Criar um Append e conectar os Parameters Speed X e Y no A e B do Append, respectivamente, depois conecte o Append no Speed do Panner.
 - Criar uma Texture Sample, converter para paramêtro e chamar de Mask, adicionar um noise em Material Expression Texture Base, em Mask.

Ex:
![image](https://user-images.githubusercontent.com/89395431/168407471-9464cdba-ddf1-4ed4-a9ee-20f63d5a72bd.png)

 - Conectar o Panner no Texture Sample.
 - Criar um 3 Point Levels e conectar o R do Texture Sample no Texture (S) dele.
 - Criar um Vetor de Parâmetros e chamar de Mask Controls, mudar os nomes dos canais, em Parameter Customization para R: Low, G: Med, B: High.

![image](https://user-images.githubusercontent.com/89395431/168407626-f94466cf-6a1b-4334-a00c-1795f7208d7d.png)

 - Em Material Expression Vector Parameter, alterar os valores de Low, Med e High para 0, 0.5 e 1, respectivamente.

![image](https://user-images.githubusercontent.com/89395431/168407656-d1b1fcac-7d3d-4608-874e-1e51f6be7dbd.png)

 - Conectar o Low, Med e High em New Black Value (S), New Middle Value (S) e New White Value (S), respectivamente.

![image](https://user-images.githubusercontent.com/89395431/168407681-3f159600-6a45-42fb-b7b0-eb3eafd719a1.png)

 - Criar um Multiply e conectar o Result do 3 Point Levels nele.
 - Conectar o B do Multiply na direita do OneMinus abaixo.
 - Conectar o Multiply no Multiply que se encontra na direita do OneMinus.

A sua Blueprint deve ficar assim: 

![image](https://user-images.githubusercontent.com/89395431/168408059-3acfb5ac-9dfa-4598-95a9-c1fbdbe668bd.png)
![image](https://user-images.githubusercontent.com/89395431/168408064-7f5e8a7a-962a-40f6-8f7c-9abe15b32493.png)
![image](https://user-images.githubusercontent.com/89395431/168408069-9d0ea4a1-b435-4b55-a27f-4bc0070af75a.png)


Agora você pode salvar e alterar as configurações para dar movimento para a sua névoa.


 








