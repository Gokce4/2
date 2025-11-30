#include <iostream>
using namespace std;

// Fonksiyon: siralaPil
// Parametre: 6x4 matris (her satir bir IHA, kolonlar: agirlik, pil, gps, ruzgar)
// Sadece pil kolonuna gore buyukten kucuge siralar
void siralaPil(int iha[6][4]) {
    for(int i = 0; i < 5; i++) {
        for(int j = 0; j < 5-i; j++) {
            if(iha[j][1] < iha[j+1][1]) {
                // Satirlari degistir
                for(int k = 0; k < 4; k++) {
                    int temp = iha[j][k];
                    iha[j][k] = iha[j+1][k];
                    iha[j+1][k] = temp;
                }
            }
        }
    }
}

// Fonksiyon: agirlikOrtalamasi
// Parametre: 6x4 matris
// Donus: agirliklarin ortalamasi
double agirlikOrtalamasi(int iha[6][4]) {
    int toplam = 0;
    for(int i = 0; i < 6; i++) {
        toplam += iha[i][0];
    }
    return (double)toplam / 6.0;
}

int main() {
    // IHA bilgileri: agirlik, pil, gps, ruzgar
    int iha[6][4] = {
        {8, 70, 60, 20},
        {12, 90, 80, 15},
        {5, 35, 55, 10},
        {9, 60, 40, 45},
        {7, 50, 70, 30},
        {11, 80, 65, 25}
    };

    // Pil seviyesine gore sirala
    siralaPil(iha);

    cout << "Pil seviyesine gore siralanmis IHA listesi:" << endl;
    cout << "Agirlik\tPil\tGPS\tRuzgar" << endl;
    for(int i = 0; i < 6; i++) {
        cout << iha[i][0] << "\t" << iha[i][1] << "\t"
             << iha[i][2] << "\t" << iha[i][3] << endl;
    }

    // Agirlik ortalamasini hesapla
    double ortalama = agirlikOrtalamasi(iha);
    cout << "\nIHA'larin ortalama agirligi: " << ortalama << " kg" << endl;

    return 0;
}
