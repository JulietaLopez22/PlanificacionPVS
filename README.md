/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Class.java to edit this template
 */
package planificacionprocesos;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;

public class PVS {

    /** Hebra*/
    public static class Hebra {
        public final int id;          //  proceso
        public final String nombre;
        public final int llegada;     // llegada 
        public final int rafaga;      // rafaga
        public final int u;           // factor de usuario
        public final int r;           // recursos 

        public int restante;          // rafaga restante
        public int saltos = 0;        // s_i
        public int llegadaListo;      // L_i 

        // result
        public int inicio = -1;
        public int fin = -1;
        public Hebra(int id, String nombre, int llegada, int rafaga, int u, int r) {
            this.id= id;
            this.nombre =nombre;
            this.llegada= llegada;
            this.rafaga =rafaga;
            this.u =u;
            this.r = r;
            this.restante =rafaga;
            this.llegadaListo =llegada;
        }

        
        public double costo() {
            return (restante*(double)u) /(1 +r);
        }

        public void entrarAListo(int instante) {
            saltos =0;
            llegadaListo = instante;
        }

        public int espera()  {return fin- llegada -rafaga;}  // esperas inter
        public int retorno() { return fin -llegada; }           
    }

    private final int V; //ventana >= 1)
    private final int S; // saltos max

    public PVS(int ventana, int saltosMax) {
        if (ventana <1) throw new IllegalArgumentException("V debe ser >= 1");
        if (saltosMax <0) throw new IllegalArgumentException("S debe ser >=0");
        this.V =ventana;
        this.S= saltosMax;
    }

 
    public Hebra elegir(List<Hebra> listos) {
        if (listos.isEmpty()) return null;

        // Fila por llegada 
        listos.sort(Comparator.<Hebra>comparingInt(h -> h.llegadaListo)
                              .thenComparingInt(h -> h.id));

        // primeras 5 de la fila
        List<Hebra> ventana = listos.subList(0, Math.min(V, listos.size()));

        // Regla s >= S - mayor s, empate menor L
        Hebra elegida =null;
        for (Hebra h : ventana) {
            if (h.saltos >= S) {
                if (elegida == null
                        || h.saltos > elegida.saltos
                        || (h.saltos == elegida.saltos && h.llegadaListo < elegida.llegadaListo)) {
                    elegida = h;
                }
            }
        }

        // menor costo, empate menor L (ventana)
        if (elegida == null) {
            elegida =ventana.get(0);
            for (Hebra h : ventana) {
                if (h.costo() <elegida.costo()) elegida = h;
            }
        }

        // Las no elegidas de la ventana ganan un salto
        for (Hebra h : ventana) {
            if (h !=elegida) h.saltos++;
        }

        listos.remove(elegida);
        return elegida;
    }

    
    // Si no hay nadie listo, el reloj salta a la siguiente llegada.
     
    public List<Hebra> simular(List<Hebra> hebras) {
        List<Hebra> pendientes = new ArrayList<>(hebras);
        pendientes.sort(Comparator.<Hebra>comparingInt(h -> h.llegada).thenComparingInt(h -> h.id));

        List<Hebra> listos =new ArrayList<>();
        List<Hebra> orden = new ArrayList<>();
        int t = 0;

        while (!pendientes.isEmpty() || !listos.isEmpty()) {
            // nuevo - listo
            while (!pendientes.isEmpty() && pendientes.get(0).llegada<= t) {
                Hebra h= pendientes.remove(0);
                h.entrarAListo(h.llegada);
                listos.add(h);
            }
            if (listos.isEmpty()) {          // pcu ociosa
                t =pendientes.get(0).llegada;
                continue;
            }

            // listo - Ejecutando
            Hebra h =elegir(listos);
            h.inicio =t;
            t += h.restante;                 // corre ha terminar
            h.restante =0;
            h.fin = t;                       // Ejecutando - terminado
            orden.add(h);
        }
        return orden;
    }

    public static void main(String[] args) {
        List<Hebra> hebras =new ArrayList<>();
        hebras.add(new Hebra(1,"A",0,6,2,0));
        hebras.add(new Hebra(2,"B",1,2, 2,0));
        hebras.add(new Hebra(3,"C",2,4, 1,0));
        hebras.add(new Hebra(4,"D",3,1,3, 0));
        hebras.add(new Hebra(5,"E1",4,2,2,1));
        hebras.add(new Hebra(6, "E2",4, 1,2,1));
        hebras.add(new Hebra(7,"F",8,1,1,0));

        PVS pvs = new PVS(3, 2);
        List<Hebra> orden = pvs.simular(hebras);

        StringBuilder gantt = new StringBuilder();
        double sumEspera = 0, sumRetorno = 0;
        for (Hebra h : orden) {
            gantt.append(String.format("%s[%d-%d] ", h.nombre, h.inicio, h.fin));
            sumEspera += h.espera();
            sumRetorno +=h.retorno();
        }
        System.out.println("gant: " + gantt);
        System.out.printf("T.P.E = %.2f ut%n", sumEspera / orden.size());
        System.out.printf("T.P.R (fin - llegada) = %.2f ut%n", sumRetorno / orden.size());
    }
}
