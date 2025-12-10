# EyOD_C3_TP03_ordenamiento_search
Algoritmos de ordenamiento y búsqueda ************************************************* ALGORITMO BURBUJA ************************************************************
/*
ITESS-TICS AGOSTO-DICIEMBRE 2025
TI-301  ESTRUCTURA Y ORGANIZACION DE DATOS
PROGRAMADOR: María José
DESCRIPCION: Practica estructuras y organización de datos
FECHA; 09-Diciembre-2025
PRACTICA: Algoritmo burbuja 1 000 000 datos
 */
package OrdenamientoyBusqueda;

import java.util.Random;

public class Burbuja {

    public static void main(String[] args) {

        int n = 1000000; 
        int[] arreglo = new int[n];
        Random random = new Random();

  
        for (int i = 0; i < n; i++) {
            arreglo[i] = random.nextInt(1000000);
        }

        System.out.println("Iniciando");

        long inicio = System.currentTimeMillis();

        // algoritmo burbuja
        for (int i = 0; i < arreglo.length - 1; i++) {
            for (int j = 0; j < arreglo.length - 1 - i; j++) {
                if (arreglo[j] > arreglo[j + 1]) {
                    int aux = arreglo[j];
                    arreglo[j] = arreglo[j + 1];
                    arreglo[j + 1] = aux;
                }
            }
        }

        long fin = System.currentTimeMillis();
        System.out.println("Burbuja = " + (fin - inicio));
    }
}
Algoritmos de ordenamiento y búsqueda ************************************************* ALGORITMO BinarySearch ************************************************************
/*
ITESS-TICS AGOSTO-DICIEMBRE 2025
TI-301  ESTRUCTURA Y ORGANIZACION DE DATOS
PROGRAMADOR: María José
DESCRIPCION: Practica estructuras y organización de datos
FECHA; 09-Diciembre-2025
PRACTICA: Algoritmo que de arreglo de 1000 000 de enteros los ordene 
          y luego busque un elemento target usando binarySearch
 */
package OrdenamientoyBusqueda;

import java.util.Arrays;
import java.util.Random;

public class binarySearch {

    public static void main(String[] args) {

        int n = 1000000;
        int[] arreglo = new int[n];
        Random random = new Random();

        // llenar arreglo
        for (int i = 0; i < n; i++) {
            arreglo[i] = random.nextInt(5000000);
        }

        // target
        int target = arreglo[random.nextInt(n)];

        // ordenar
        long inicioSort = System.currentTimeMillis();
        Arrays.sort(arreglo);
        long finSort = System.currentTimeMillis();

        // binary search
        long inicioBusq = System.currentTimeMillis();
        int posicion = Arrays.binarySearch(arreglo, target);
        long finBusq = System.currentTimeMillis();

        System.out.println("Ordenamiento " + (finSort - inicioSort));
        System.out.println("Binary search " + (finBusq - inicioBusq));
        System.out.println("Target " + target + " posición " + posicion);
    }
}
Algoritmos de ordenamiento y búsqueda ************************************************* ALGORITMO QUICK SORT ************************************************************

/*
ITESS-TICS AGOSTO-DICIEMBRE 2025
TI-301  ESTRUCTURA Y ORGANIZACION DE DATOS
PROGRAMADOR: María José
DESCRIPCION: Practica estructuras y organización de datos
FECHA; 09-Diciembre-2025
PRACTICA: algoritmo para ordenar 1 000 000 de datos 
          enteros aleatorios para su ordenamiento usando quick sor
 */

package OrdenamientoyBusqueda;

import java.util.Arrays;
import java.util.Random;

public class quickSort {
    public static void main(String[] args) {

        int n = 1000000;
        int[] arreglo = new int[n];
        Random random = new Random();

        // llenar arreglo
        for (int i = 0; i < n; i++) {
            arreglo[i] = random.nextInt(1000000);
        }

        long inicio = System.currentTimeMillis();
        Arrays.sort(arreglo); 
        long fin = System.currentTimeMillis();

        System.out.println("Ordenamiento  " + (fin - inicio) );
    }
}
Algoritmos de ordenamiento y búsqueda ************************************************* ALGORITMO Target ************************************************************
/*
ITESS-TICS AGOSTO-DICIEMBRE 2025
TI-301  ESTRUCTURA Y ORGANIZACION DE DATOS
PROGRAMADOR: María José
DESCRIPCION: Practica estructuras y organización de datos
FECHA; 09-Diciembre-2025
PRACTICA: Algoritmo que hafa la búsqueda de un target en un arreglo de
          1 000 000 de datos enteros sin ordenar
 */
package OrdenamientoyBusqueda;

import java.util.Random;

public class target {

    public static void main(String[] args) {

        int n = 1000000;
        int[] arreglo = new int[n];
        Random random = new Random();

        // llenar arreglo
        for (int i = 0; i < n; i++) {
            arreglo[i] = random.nextInt(5000000);
        }

        // target a buscar
        int target = arreglo[random.nextInt(n)];

        long inicio = System.currentTimeMillis();

        int posicion = -1;
        for (int i = 0; i < arreglo.length; i++) {
            if (arreglo[i] == target) {
                posicion = i;
                break;
            }
        }

        long fin = System.currentTimeMillis();

        System.out.println("Buscando " + target);
        System.out.println("posición" + posicion);
        System.out.println("Tiempo de búsqueda " + (fin - inicio) );
    }
}
