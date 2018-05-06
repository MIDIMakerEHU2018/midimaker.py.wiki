# MIDIMaker
## Conceptos teóricos
### Consideraciones previas:
Las señales de audio a tratar se tratan de señales musicales con una única línea de melodía y monofónicas, es decir un único instrumento y una nota cada vez.

### Base teórica del algoritmo 
Para llevar a cabo la traducción del archivo de audio a un archivo MIDI, es necesario obtener los valores de las notas en cada instante de tiempo y las duraciones de dichas notas. Para obtener esta información se procesan las señales de audio, tanto en tiempo como en frecuencia, para obtener ciertas características inherentes a estas señales que permiten identificar los parámetros necesarios.

**1. Obtención de los valores de las notas**

Para explicar esta parte primero se va a considerar un caso ideal en el que los sonidos que se pueden escuchar en la señal de audio son tonos puros, es decir, funciones que matemáticamente se pueden representar como señales senoidales.

Es bien sabido que las funciones senoidales son periódicas y por lo tanto están asociadas a una determinada frecuencia según la siguiente ecuación:
f(t)=sin(⁡2πft)

Si suponemos una frecuencia de 440Hz la señal resultante tendría la siguiente forma:
![sinusoide](https://github.com/MIDIMakerEHU2018/midimaker.py/blob/master/images/sinusoide.png)

Y si se observa en el dominio de la frecuencia, a partir de 0, se puede observar una única componente en 440Hz:
![espectroSinusoide](https://github.com/MIDIMakerEHU2018/midimaker.py/blob/master/images/espectro%20-%20sinusoide.png)

Asociando esto con el ámbito musical, la nota asociada a esa determinada frecuencia es la que se denomina La4, que en un archivo MIDI se identifica con el valor 69.

En el caso ideal resulta un análisis sencillo, ya que basta con considerar la única componente frecuencial que se encuentra al llevar a cabo el análisis en el dominio de la frecuencia. Sin embargo, al analizar sonidos producidos por instrumentos musicales reales, el análisis resulta más complejo. Esto se debe a que las señales de audio, aunque periódicas, no se pueden aproximar a una única componente senoidal, sino a una suma de componentes, lo que resulta en varias componentes frecuenciales.

![espectroComponentes](https://github.com/MIDIMakerEHU2018/midimaker.py/blob/master/images/espectro%20-%20componentes.png)

En este caso, para identificar el valor de la nota correspondiente a ese sonido es necesario identificar aquella componente que se corresponde con el armónico fundamental. A veces este armónico fundamental se puede identificar fácilmente debido a que este corresponde a la componente de mayor amplitud. Pero dependiendo del instrumento es posible que alguna de las componentes en los armónicos de la frecuencia fundamental tenga mayor amplitud. Por ello para identificar la componente fundamental de forma precisa habría que identificarla en función del instrumento.

* Implementación en el programa

Para la obtención de las notas se ha empleado el método piptrack que se encuentra en el módulo core de la librería.

> librosa.core.piptrack(y=None, sr=22050, S=None, n_fft=2048, hop_length=None, fmin=150.0, fmax=4000.0, threshold=0.1)

Es necesario proporcionar la señal a analizar (y) y su frecuencia de muestreo (sr) si se cambia, o en su defecto el espectro de la señal (S), y es recomendable ajustar los valores fmin y fmax en función del rango de frecuencias que se quiera analizar. En el caso de señales musicales hay que ampliarlo.

Esta función lleva a cabo un seguimiento del “pitch”, el valor de las notas en cada instante de tiempo, a partir de la STFT parabólicamente interpolada y filtrada. Devuelve dos matrices, una que contiene los valores de las notas y la otra que contiene las magnitudes de las componentes frecuenciales.

**Nota:** Las filas de las matrices corresponden a los “bins” de la transformada de Fourier, subrangos de frecuencia, comprendidos entre las frecuencias fmin y fmax. Las columnas de las matrices corresponden a los instantes de tiempos de la señal muestreada. En aquellos bins de frecuencia en los que las componentes son despreciables en la matriz se indica 0.

A partir de este punto es necesario diferenciar la identificación de las notas en función del instrumento.

**2. Obtención de las duraciones de las notas**

Para la obtención de las duraciones de las notas, se va a analizar la señal detectando lo que se conoce como “ataque”, onset en señales musicales. Se basa en detectar el instante de tiempo en el que “se empieza a atacar”, es decir, el instante en el que comienza un aumento considerable de la amplitud. En la imagen es lo que se ve como un pico que supera un determinado umbral.

![onset](http://snikolov.weebly.com/uploads/3/9/0/4/3904101/6372100.png?460)

Se ha optado por este método porque, cuando se produce un nuevo sonido con un instrumento musical, se da este fenómeno al comienzo de cada nota. En el caso más sencillo se produce el ataque y la amplitud de la nota va decayendo, se va atenuando, hasta que se produce un nuevo sonido. El análisis en tiempo de este caso resultaría relativamente sencillo sobre la señal original, pues bastaría con detectar los instantes de tiempo en el que se producen los ataques y la duración de la nota se correspondería con la diferencia entre instantes de tiempo (sin tener en cuenta posibles silencios). Este sería el caso de instrumentos melódico-percusivos, como el piano o el xilofono. O el caso de cuerda pulsada, como la guitarra. Para otros instrumentos, como melódicos no-percusivos, este método de detección resulta poco adecuado. Aunque haya un ataque es posible que la amplitud siga aumentando o que debido a una determinada vibración u oscilación de las ondas sonoras aumente la amplitud por encima del umbral sin haberse producido un nuevo sonido.

Para solventar este inconveniente se suele recurrir a lo siguiente: uso de una envolvente de la señal para minimizar los picos adicionales y suavizar la señal, selección de picos de tal forma que se tengan en cuenta aquellos que corresponden a los ataques de sonido reales, aplicar sobre la primera derivada de la función de tal forma que disminuye la amplitud de los picos no relevantes o incluso se tienen en cuenta los valores de energía de la señal.

* Implementación en el programa

Para la obtención de las duraciones de las notas se ha empleado el método onset_detect que se encuentra en el módulo onset de la librería.

> librosa.onset.onset_detect(y=None, sr=22050, onset_envelope=None, hop_length=512, backtrack=False, energy=None, units='frames', **kwargs)

Si se quisiera utilizar el método en el caso más sencillo bastaría con indicar los valores de la señal de entrada (y), y es recomendable el de la frecuencia de muestreo (sr). 
Si se quisiera utilizar el valor de la envolvente, esta se evaluaría con la función:
> librosa.onset.onset_strength(y=None, sr=22050, S=None, lag=1, max_size=1, detrend=False, center=True, feature=None, aggregate=None, centering=None, **kwargs)

Si se quieren modificar o indicar parámetros para la selección de picos se indicarían parámetros que se incluyen en **kwargs. Por último si se quiere evaluar con la energía, es necesario que el parámetro backtrack tenga el valor True  e indicar la función de la energía, ya que si no se indica se llevaría a cabo a partir de la envolvente.
Para el cálculo de la energía se suele emplear la función:
> librosa.feature.rmse(y=None, S=None, frame_length=2048, hop_length=512, center=True, pad_mode='reflect')
 
Por otra parte, para el caso de instrumentos melódicos y no-percusivos se está optando por el método "superflux onset detection". Actualmente está en fase expetimental en este programa. 

### REFERENCIAS

1. Documentación de la librería librosa. Función piptrack del módulo core: https://librosa.github.io/librosa/generated/librosa.core.piptrack.html#librosa.core.piptrack (último acceso: 15/04/2018)
2. Imagen de “onset detection”:
http://snikolov.weebly.com/signal-onset-detection-in-the-visual-system.html
3. “A tutorial on onset detection in music signals”: http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.332.989&rep=rep1&type=pdf (último acceso: 15/04/2018)
4. Documentación de la librería librosa. Módulo onset: https://librosa.github.io/librosa/onset.html (último acceso: 15/04/2018)
5. Documentación de la librería librosa. Función rmse del módulo feature: https://librosa.github.io/librosa/generated/librosa.feature.rmse.html (último acceso: 15/04/2018)
6. Superflux onset detection implementation on librosa: https://librosa.github.io/librosa/auto_examples/plot_superflux.html (último acceso: 15/04/2018)

