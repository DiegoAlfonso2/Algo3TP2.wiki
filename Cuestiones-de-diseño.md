# Cuestiones de diseño
### Lógica de cambio de modo en el AlgoFormer o en el Modo
#### Como está ahora:
    public class OptimusHumanoide extends Modo {

        @Override
        public Modo cambiarModo() {
            return new OptimusAlterno();
        }
    }

#### Modificación propuesta (como estaba originalmente):
    public class AlgoFormer implements Contenido {
    
        private Modo modoActivo;
        private Modo modoInactivo;

        protected AlgoFormer(Modo humanoide, Modo alterno) {
            this.modoActivo = humanoide;
            this.modoInactivo = alterno;
        }

        public void cambiarModo() {
            Modo tmp = modoActivo;
            modoActivo = modoInactivo;
            modoInactivo = tmp;
        }
    }

    public class Optimus extends AlgoFormer {
    
        public Optimus() {
            super(new OptimusHumanoide(), new OptimusAlterno());
        }

    }

#### Ventajas
- Un modo no conoce al otro (y por lo tanto no está está acoplado con el otro). Sólo el AlgoFormer conoce al otro
- Es fácil agregar un modo nuevo, y no requiere modificar los otros modos para agregarlo.
- El AlgoFormer conoce todos sus modos. Tiene gobierno sobre cómo se cambia de modo y puede aplicar una modificación a todos los modos o imponer una limitación sobre el cambio de modo si fuese necesario.

#### Desventajas
Esto lo tendría que completar Cristian =P