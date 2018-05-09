# Fase 1 (18/04)
A primeira fase consiste na visualização de um modelo mais complexo do que os apresentados em aula (maior número de vértices e faces) utilizando uma definição explícita dos dois shaders (_Vertex Shader_ e _Fragment Shader_). Esse objeto pode ser obtido a partir de um arquivo, como o caso de arquivos .obj.

## O que foi utilizado?
* Javascript para utilizar o WebGL, mais especificamente a biblioteca _three.js_;
* Utilização da biblioteca _OBJLoader_ para facilitar o carregamento do objeto;
* Objeto 3D obtido a partir de um arquivo .obj.

## Descrição
Esta primeira fase exigiu a criação de scripts para elaboração da cena em WebGL. Estes scripts estão inclusos no arquivo index.html, que possui uma estrutura html simples para exibição da cena.

Existem três scripts no arquivo citado: um para o _vertex shader_, um para o _fragment shader_ e um para a cena como um todo. Como visto em aula, o _vertex shader_ e o _fragment shader_ definem valores para variáveis globais, que são _gl_Position_ e _gl_FragColor_ respectivamente. A biblioteca _three.js_ traz certa facilitação a esse processo ao não exigir a definição explícita de alguns valores, obtendo-os automaticamente. Isso pode ser observado claramente no _vertex shader_, que utiliza matrizes definidas por esta biblioteca.

Ainda que os shaders estejam explicitamente declarados nesta fase, a _three.js_ define estes valores implicitamente. Logo, para que os valores declarados sejam aplicados ao objeto, é necessário utilizar-se de um recurso chamado _shader material_. Pode-se observar seu uso no script de definição da cena.

Neste mesmo script, existem certas configurações não exigidas para este momento mas que foram necessárias para a realização desta fase, como configurações de câmera, iluminação e animação.

