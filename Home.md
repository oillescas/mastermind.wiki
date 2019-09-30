UML

![uml](https://plantuml-server.kkeisuke.app/svg/RL9BJmCX4BxpA-Qe9jjVO4oDjvwCDV4ymaXHbjaCaCRNVnVsPRlRs_2z-8QmZGabvTOhfJt62C_uwaduMq7dyVFgMW6r7NsXx39PBkVVIRdB5WtkIGibB7hG1z8V0rfzyDwFzvumiRW1IxnFueBjWqvp7eMxJ758Eb41M4fF5BDFQBW75WsguStf0yQbimWfv1OUsBEeoJM7LQCXDDLdi4LBfan7SObwkuilBWIIAKkDRmCtJNDtllubQjv8gJCjR3PhoLenrnov8NfSPOHkVnh3nz0iobncLtrc0BX6_r-er9Q2AP_Y3m00.svg)


```
@startuml

class Tablero{
 play()
 empezarJuego()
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
  deads
  damaged
  write()
  isWinner()
  }


Tablero *--> JugadaSecreta
Tablero *--> JugadaPropuesta

JugadaSecreta ..> JugadaPropuesta
JugadaSecreta ..> Resultado
Jugada *--> Color

Jugada <|-down- JugadaSecreta
Jugada <|-down- JugadaPropuesta

JugadaPropuesta o--> Resultado


@enduml
'''
