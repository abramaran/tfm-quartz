![[Pasted image 20261214000520.png]]

Hasta este momento, me he empeñado en escribir [[Post 6. Mejorando la electrónica|sobre la parte tecnológica]] de mi proyecto, el arduino, las gafas, el motor... Todo eso está muy bien, pero he estado esquivando la pregunta que como ingeniero se me escapa más: qué forma va a tener la escultura rotatoria??

Las limitaciones están muy marcadas. Tiene que ser una figura ligera, de poliespán o impresión 3D hueca, para ser capaz de girar muy rápido. Debería tener una forma interesante por diferentes caras que le dé sentido al efecto giratorio. Y sobretodo, debe ser algo que yo, que no tengo ni idea de escultura, sea capaz de hacer.

Entonces recordé una ilusión óptica que cumple todos los requisitos: los cilindros ambiguos del matemático Kokichi Sugihara. La versión más simple de esta ilusión consiste en una figura tridimensional que, mirada desde un punto de vista, parece un cilindro, y mirada desde otro punto de vista, pasa a ser un paralelogramo. Normalmente toman la forma de tubo, pero no tienen por qué ser formas cerradas.

<iframe width="560" height="315" src="https://www.youtube.com/embed/SzC-pV_moFc?si=mLtpbbHbBgTYca5q" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

Para crear este tipo de objetos se siguen tres algoritmos. El primero, determina a partir de dos curvas (nuestras dos formas visibles iniciales) los puntos que forman lo que será cada uno de los bordes de nuestro cilindro. El segundo consiste en unir los puntos de estos dos bordes para formar el tubo del cilindro. Y el algoritmo final verifica que la figura no tenga intersecciones consigo misma y, por tanto, sea viable. Hay una explicación detallada del proceso en el [paper original](https://docslib.org/doc/2072972/ambiguous-cylinders-a-new-class-of-impossible-objects).

Usando esta técnica podría hacer figuras que den mucho juego al controlar su ángulo de visionado. Coreografiando el momento de apertura con las gafas, se podría hacer parecer que una forma se transforma en la otra, que se *glitchee* mostrando por momentos la forma extraña que tiene por el lado, o incluso mostrar una figura en el ojo izquierdo y una distinta en el derecho.