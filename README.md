//Hayatta_Kalma_S-mulatoru
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
int main() {

    setbuf(stdout, NULL);


    srand(time(NULL));


    int saglik = 100;
    int enerji = 100;
    int yemek = 0;
    int siginak = 0;
    char komut;

    printf("=== HAYATTA KALMA SIMULATORU ===\n");
    printf("Hayatta kalmak icin dogru kararlari ver!\n");


    do {
        printf("\n-----------------------------------------------------------------------\n");
        printf("SAGLIK: %-3d | ENERJI: %-3d | YEMEK: %-3d | ", saglik, enerji, yemek);


        if (siginak == 1) {
            printf("SIGINAK: VAR\n");
        } else {
            printf("SIGINAK: YOK\n");
        }
        printf("-------------------------------------------------------------------------\n");

        printf("KOMUTLAR: [A]vlan [S]iginak [R]inlen [F]Tehlike [P]uzzle [E]nvanter [X]Cikis\n");
        printf("Seciminiz: ");


        scanf(" %c", &komut);


        switch (komut) {

           
            case 'A': case 'a':
                printf("\n>> Avlanmaya ciktin...\n");

                if (enerji < 10) {
                    printf("! YETERSIZ ENERJI. Avlanmak icin en az 10 enerji lazim. Once dinlen (R).\n");
                }
                else {
                    enerji -= 10;
                    printf("   -> (-10 Enerji) Efor sarf ettin...\n");

                    int sans = rand() % 100;


                    if (sans < 40) {
                        printf("+ TEBRIKLER! Basarili avlanma.\n");
                        yemek++;
                        enerji += 15;
                        printf("   -> (+1 Yemek) Envantere eklendi.\n");
                        printf("   -> (+15 Enerji) Avlanmak sana guc verdi!\n");

                        if (enerji > 100) {
                            enerji = 100;
                            printf("   -> (Bilgi) Enerjin maksimum seviyede.\n");
                       }
                        break;
                    }

                    else if (sans >= 40 && sans < 70) {
                        printf("! DIKKAT! Basarisiz avlanma,YARALANDIN!\n");
                        saglik -= 15;
                        printf("   -> (-15 Saglik) Enerji Kaybettin.\n");
                    }

                    else {
                        printf("- Maalesef hicbir sey bulamadin. Bosuna yoruldun.\n");
                    }
                }
                break;


            case 'S': case 's':
                if (siginak == 1) {
                    printf("! Zaten guvenli bir siginagin var. Ikinciye gerek yok.\n");
                }
                else {
                    printf("\n>> Siginak insa etmeye calisiyorsun...\n");
                    printf("(Gereken: 20 Enerji VE 2 Yemek)\n");

                    
                    if (enerji >= 20 && yemek >= 2) {
                        printf("+ BASARILI! Guvenli bir siginak insa ettin.\n");
                        siginak = 1;  
                        enerji -= 20; 
                        yemek -= 2;  
                    }
                    else {
                        printf("! BASARISIZ. Yeterli kaynagin yok.\n");
                        
                        if (enerji < 20) printf("- Enerjin eksik (%d/20).\n", enerji);
                        if (yemek < 2)   printf("- Yemegin eksik (%d/2).\n", yemek);
                    }
                }
                break;


            case 'R': case 'r':
                printf("\n>> Guvenli bir yerde dinlenmeye cekildin...\n");

                enerji += 20;
                saglik += 10;
                printf("   -> (+20 Enerji) Gucun yerine geldi.\n");
                printf("   -> (+10 Saglik) Biraz iyilestin.\n");

                
                if (enerji > 100) {
                    enerji = 100;
                    printf("   -> (Bilgi) Enerjin maksimum seviyede.\n");
                }
                if (saglik > 100) {
                    saglik = 100;
                    printf("   -> (Bilgi) Sagligin maksimum seviyede.\n");
                }
                break;


            case 'E': case 'e':
                printf("\n=== DETAYLI ENVANTER ===\n");
                printf("Cantandaki Yemek : %d Adet\n", yemek);
                printf("Fiziksel Saglik  : %%%d\n", saglik);
                printf("Kalan Enerji     : %%%d\n", enerji);
                printf("Barinak Durumu   : %s\n", siginak == 1 ? "GUVENLI" : "YOK");
                printf("========================\n");
                break;


            case 'F': case 'f':
                printf("\n!!! UYARI: BOLGEDE BUYUK KARMASA CIKTI !!!\n");
                printf("!!! 5 Dalgalik bir hasar geliyor... !!!\n");


                for (int i = 1; i <= 5; i++) {
                    printf(">> Dalga %d Vuruyor... ", i);

                    int hasar;

                    if (siginak == 1) {
                        hasar = rand() % 5;
                        printf("[Siginaktasin] -> -%d Saglik\n", hasar);
                    } else {
                        hasar = (rand() % 10) + 5;
                        printf("[KORUNMASIZSIN!] -> -%d Saglik\n", hasar);
                    }

                    saglik -= hasar;


                    if (saglik <= 0) {
                        break;
                    }
                }
                break;


            case 'P': case 'p':
                printf("\n>> KILITLI BIR KAPI BULDUN!\n");
                printf(">> Iceri girmek icin sifreyi cozmelisin (Ipucu: 1-9 arasi bir rakam).\n");

                char girilen_sifre;


                do {
                    printf("Sifreyi Giriniz: ");
                    scanf(" %c", &girilen_sifre);

                    if (girilen_sifre != '5') {
                        printf("! YANLIS SIFRE. Kapi acilmadi. Tekrar dene!\n");
                    }

                } while (girilen_sifre != '3');

                printf("+ SIFRE DOGRU! Kapi acildi.\n");
                printf(">> Iceride gizli stok buldun! (+2 Yemek, +20 Enerji)\n");
                yemek += 2;
                enerji += 20;


                if (enerji > 100) enerji = 100;
                break;


            case 'X': case 'x':
                printf("Oyundan cikiliyor... Iyi gunler!\n");
                break;

            default:
                printf("! Gecersiz komut. Lutfen listedeki harflerden birini girin.\n");
        }


        if (saglik <= 0) {
            printf("\n!!! OLDUNUZ. Sagliginiz tukendi ve hayatta kalamadiniz. !!!\n");
            printf("!!! OYUN BITTI !!!\n");
            break;
        }

    } while (komut != 'X' && komut != 'x');

    printf("\nSimulasyon Sonlandirildi.\n");

    return 0;
}
