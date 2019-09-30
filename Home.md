UML

![uml](https://plantuml-server.kkeisuke.app/svg/RPBBJiCm44Nt_WelALBw1QWgOe7K5QBi48kfCxY6YHtveGeA_uuVgVEWE-TUdpjth6oT1-j3Hum90kVu2nm8hJappZ-2X1RsA2nwgD_koPe-OEJSwrjKUuAlcrKyODVZDzXTG6coeBGI2aX5SKZDSg-qdok46B4KNhEZ_dkfj9lsICN44SLdKJDVYjqJWZTM5SsRlRTAonmqpQaZplDRd4lqp-W2UMXBhqM31BmhSGIt9ED5rA7Z3uQCPHUgXYLGexGcWGS2BV89tIFeQDkIm8OduRTDivalVSsgUrHplTwCCncR9MHp2Vw_CUB5AmE7jGRfxgTfpKatYuhNtN4OMmZSfEX9NxP5tSO_yGy0.svg)


```
@startuml

class Tablero{
  jugadaSecreta
  jugadasPropuestas[]
  play()
  empezarJuego()
  inicializarTablero()
  pintarTablero()
  leerJugadaPropuesta()
}

class JugadaSecreta{
  checkJugada()
  jugadaAleatoria()
  toString()
}
class JugadaPropuesta{
  toString()
  getResultado()
  }

class Jugada{
  fichas
  toString()
  }

enum Color


class Resultado{
  negros
  blancos
  esGanador
  }


Tablero *--> JugadaSecreta
Tablero *--> JugadaPropuesta
Tablero ..> Resultado

JugadaSecreta ..> JugadaPropuesta
JugadaSecreta ..> Resultado
Jugada *--> Color

Jugada <|-down- JugadaSecreta
Jugada <|-down- JugadaPropuesta

JugadaPropuesta o--> Resultado


@enduml
```
