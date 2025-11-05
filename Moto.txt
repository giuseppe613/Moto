//Programma per visualizzare marca di una moto, colore, gare effettuate e capienza serbatoio
package moto;
// Libreria
import java.util.*;
// Classe Moto
public class Moto {
    // Attributi
    String nome;
    String colore;
    int numero_gare;
    float carburante;
// Metodo vuoto
public Moto() {}
// Metodo parametrizzato
public Moto(String nome, String colore, int numero_gare, float carburante) {
        this.nome = nome;
        this.colore = colore;
        this.numero_gare = numero_gare;
        this.carburante = carburante;
}
    // Metodo per visualizzare i dati
public void Visualizza_Dati() {
        System.out.println("Nome Moto: " + nome);
        System.out.println("Colore: " + colore);
        System.out.println("Numero di gare fatte: " + numero_gare);
        System.out.println("Capacità del serbatoio: " + carburante + " litri");
}
// Metodo per aumentare di uno il numero delle gare
public void Aumenta_Gara() {
        numero_gare++;  // Aumenta il numero delle gare di 1
        System.out.println("Numero di gare aggiornato: " + numero_gare);
}
public static void main(String[] args) {
        // Creazione di due oggetti moto
        // Creazione oggetto 1 con metodo vuoto
        Moto moto1 = new Moto();
        moto1.nome = "Yamaha R1";
        moto1.colore = "Blu";
        moto1.numero_gare = 30;
        moto1.carburante = 17.0f;
        // Visualizzazione dei dati della Moto 1
        System.out.println("Dati della Moto 1:");
        moto1.Visualizza_Dati();
        // Separatore
        System.out.println();
        // Aumento delle gare per la moto1
        moto1.Aumenta_Gara();  // Incrementa il numero delle gare
        // Separatore
        System.out.println();
        // Creazione oggetto 2 con metodo parametrizzato
        Moto moto2 = new Moto("Ducati Panigale", "Rosso", 25, 16.5f);
        // Visualizzazione dei dati della Moto 2
        System.out.println("Dati della Moto 2:");
        moto2.Visualizza_Dati();
        // Separatore
        System.out.println();
        // Aumento delle gare per la moto2
        moto2.Aumenta_Gara();  // Incrementa il numero delle gare
    }
}
