#include <iostream>
using namespace std;

const int N = 10;   // Tamaño fijo del arreglo (10 tiempos)
int arrOriginal[N]; // Arreglo original
int arrTrabajo[N];  // Copia para ordenar

void copiarArray(int origen[], int destino[], int n) {
    for (int i = 0; i < n; i++) {
        destino[i] = origen[i];
    }
}

void llenarArray(int a[], int n) {
    for (int i = 0; i < n; i++) {
        int valor;
        do {
            cout << "Ingrese tiempo positivo #" << i+1 << ": ";
            cin >> valor;
            if (valor <= 0) {
                cout << "Error: el tiempo debe ser un entero positivo.\n";
            }
        } while (valor <= 0);
        a[i] = valor;
    }
}


void mostrarArray(int a[], int n) {
    cout << "[ ";
    for (int i = 0; i < n; i++) {
        cout << a[i];
        if (i < n - 1) cout << ", ";
    }
    cout << " ]" << endl;
}

void ordenarSelectionAscendente(int a[], int n) {
    int paso = 1;
    for (int i = 0; i < n - 1; i++) {
        int min = i;
        for (int j = i + 1; j < n; j++) {
            if (a[j] < a[min]) {
                min = j;
            }
        }
        // Intercambio
        int temp = a[i];
        a[i] = a[min];
        a[min] = temp;

        cout << "Paso " << paso++ << ": ";
        mostrarArray(a, n);
    }
    cout << "Resultado final (ascendente): ";
    mostrarArray(a, n);
}

void ordenarInsertionDescendente(int a[], int n) {
    int paso = 1;
    for (int i = 1; i < n; i++) {
        int key = a[i];
        int j = i - 1;
        while (j >= 0 && a[j] < key) { // Descendente
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;

        cout << "Paso " << paso++ << ": ";
        mostrarArray(a, n);
    }
    cout << "Resultado final (descendente): ";
    mostrarArray(a, n);
}

int main() {
    int opcion;
    bool datosIngresados = false;

    do {
        cout << "\n==== MENU ====\n";
        cout << "1. Registrar datos (10 enteros positivos)\n";
        cout << "2. Mostrar arreglo original\n";
        cout << "3. Ordenar ascendente (Selection Sort)\n";
        cout << "4. Ordenar descendente (Insertion Sort)\n";
        cout << "5. Salir\n";
        cout << "Seleccione una opcion: ";
        cin >> opcion;

        switch (opcion) {
            case 1:
                llenarArray(arrOriginal, N);
                datosIngresados = true;
                break;
            case 2:
                if (datosIngresados) {
                    cout << "Arreglo original: ";
                    mostrarArray(arrOriginal, N);
                } else {
                    cout << "Primero debe ingresar los datos.\n";
                }
                break;
            case 3:
                if (datosIngresados) {
                    copiarArray(arrOriginal, arrTrabajo, N);
                    cout << "Proceso de Selection Sort Ascendente:\n";
                    ordenarSelectionAscendente(arrTrabajo, N);
                } else {
                    cout << "Primero debe ingresar los datos.\n";
                }
                break;
            case 4:
                if (datosIngresados) {
                    copiarArray(arrOriginal, arrTrabajo, N);
                    cout << "Proceso de Insertion Sort Descendente:\n";
                    ordenarInsertionDescendente(arrTrabajo, N);
                } else {
                    cout << "Primero debe ingresar los datos.\n";
                }
                break;
        }
    } while (opcion != 5);

    return 0;
}# Primertaller.c
