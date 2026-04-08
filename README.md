import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        PilaNumeros pila = new PilaNumeros();

        System.out.print("Ingrese cantidad de elementos: ");
        int n = sc.nextInt();

        // Llenar la pila
        for (int i = 0; i < n; i++) {
            System.out.print("Ingrese número: ");
            int num = sc.nextInt();
            pila.agregar(num);
        }

        System.out.println("\nPila original:");
        pila.mostrar();

        // Procesar pila
        pila.procesarPila();

        System.out.println("\nPila modificada:");
        pila.mostrar();
    }
}


public class Metodos {

    public static int validarNumero(int num) {
        // 1. Si es negativo → 0
        if (num < 0) {
            return 0;
        }

        // 2. Si está entre 8 y 20 → 50
        if (num >= 8 && num <= 20) {
            return 50;
        }

        // 3. Si es >60 y <62 → 100
        if (num > 60 && num < 62) {
            return 100;
        }

        // Si no cumple nada, queda igual
        return num;
    }
}


import java.util.Stack;

public class PilaNumeros {

    private Stack<Integer> pila;

    public PilaNumeros() {
        pila = new Stack<>();
    }

    public void agregar(int num) {
        pila.push(num);
    }

    public void procesarPila() {
        Stack<Integer> pilaAux = new Stack<>();

        // Procesamos cada elemento
        while (!pila.isEmpty()) {
            int num = pila.pop();
            int nuevo = Metodos.validarNumero(num);
            pilaAux.push(nuevo);
        }

        // Restaurar a la pila original
        while (!pilaAux.isEmpty()) {
            pila.push(pilaAux.pop());
        }
    }

    public void mostrar() {
        System.out.println(pila);
    }
}
