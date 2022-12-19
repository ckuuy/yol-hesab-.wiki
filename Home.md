import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        int km, yas, mesafe;
        double normalTutar, tutarYi, toplamTutar;
        Scanner int = new Scanner(System.in);

        System.out.print("Mesafeyi km türünden giriniz: ");
        km = int.nextInt();

        System.out.print("Yaşınızı giriniz: ");
        yas = int.nextInt();


        System.out.print("Yolculuk tipini giriniz (1 => Tek Yön , 2 => Gidiş Dönüş ):");
        mesafe = int.nextInt();
        if (((mesafe == 1) || (mesafe == 2)) && (yas > 0) && (km > 0)) {

            normalTutar = km * 0.10;

            if (yas < 12) {
                tutarYi = normalTutar * 0.50;
            } else if ((yas < 24) && (12 < yas)) {
                tutarYi = normalTutar * 0.90;
            } else if (yas > 65) {
                tutarYi = normalTutar * 0.70;
            } else {
                tutarYi = normalTutar;
            }
            if (mesafe == 1) {
                toplamTutar = tutarYi;
            } else {
                toplamTutar = (tutarYi * 0.8) * 2;
            }
            System.out.println("Toplam Tutar: " + toplamTutar);

        } else {
            System.out.print("Hatalı Veri Girdiniz !");
        }
    }
}