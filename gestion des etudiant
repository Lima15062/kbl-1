#include <stdio.h>
#include <stdlib.h>
typedef enum {
	NKOLLO,
	PASSABLE ,
	ASSEZ_BIEN,
	BIEN,
	TRES_BIEN,
	EXCELLENT,
} Mention;
typedef struct {
	int matricule;
	char nom [50];
	char prenom [50];
	int age;
	float note[10] ;
	float moyenne ;
	char mention ;
}Etudiant;
float calculerMoyenne(float note[], int taille){
int i;
float somme=0;
for(i=0;i<taille;i++){
	somme+=note[i];
}
return somme/taille;
}

float determinationMention ( float moyenne){
	if (moyenne < 10){
		return NKOLLO;
	} 
	if (moyenne > 10, moyenne <12){
		return PASSABLE;
	}
	if(moyenne >12, moyenne <14){
	}
	return ASSEZ_BIEN;
	
		if(moyenne >=14, moyenne <16){
	}
	return BIEN;
		if(moyenne >=16, moyenne <18){
	}
	return TRES_BIEN;
		if(moyenne >=18, moyenne <=20){
	}
	return EXCELLENT;
}
void ajouterEtudiant (Etudiant tab[], int *n){
	int i;
	Etudiant e;// e contient plusieur champ et nous avont cree une variable e de type etudiant 
	/* le . sert a acceder au champ dune structure*/
	e.matricule=*n+1;/*pour avoir un matricule unique */
	printf("nom\n");
	scanf("%s",e.nom);
		printf ("prenom\n");
		scanf("%s",e.prenom);
		printf ("age\n");
		scanf("%d",&e.age);
		/*..................................................*/
		for (i=0; i<10; i++){ //la boucle remplit les 10 notes 
		printf("Note %d :",i+1);
		scanf("%f",&e.note[i]); // lire la note de letudiat qui est dans la table de i
		
			}
e.moyenne = calculerMoyenne(e.note,10);
e.mention=determinationMention(e.moyenne);
tab[*n]=e;
(*n)++; // on met letudiant dans le tableau 

}
/*....................................................................*/

void afficherEtudiant (Etudiant tab[], int n){
	int i;
	for (i=0; i<n;i++){
	printf ("\nMatricule: %d\n", tab[i].matricule);
	printf("Nom: %s %s\n",tab[i].nom, tab[i].prenom);
	printf("moyenne: %.2f\n",tab[i].moyenne);
printf("\nMention   : ");
        switch(tab[i].mention) {
			case NKOLLO: printf("NKOLLO"); break;
            case PASSABLE:   printf("Passable"); break;
            case ASSEZ_BIEN: printf("Assez Bien"); break;
            case BIEN:       printf("Bien"); break;
            case TRES_BIEN:  printf("Tres Bien"); break;
            case EXCELLENT:  printf("Excellent"); break;
            default:         printf("Non definie");
        }
        printf("\n----------------------\n");
    }
}
void sauvegarder(Etudiant tab[], int n) {
    FILE *f = fopen("etudiants.dat", "wb");
    fwrite(&n, sizeof(int), 1, f);
    fwrite(tab, sizeof(Etudiant), n, f);
    fclose(f);
}
void charger(Etudiant tab[], int *n) {
    FILE *f = fopen("etudiants.dat", "rb");/* ouvre le fichier pour lire les donnees binaires*/
    if(f != NULL) {
        fread(n, sizeof(int), 1, f);
        fread(tab, sizeof(Etudiant), *n, f);
        fclose(f);
    }
}
int main() {
Etudiant tab[500];
int n=0;
int choix;
printf("....SYSTEME DE GESTION DES ETUDIANTS....\n");
charger (tab,&n);
/* la boucle principale de mom programme */
do{
	printf("\n....MENU....\n");
	printf("tapez 1, pour ajouter un etudiant\n");
		printf("tapez 2, pour afficher les etudiants etudiants\n");
		printf("tapez 3, pour sauvegarder les etudiants\n");
		printf("tapez 4, quittez\n");
scanf("%d", &choix);
switch(choix){
	case 1:
	ajouterEtudiant(tab,&n);
	break;
	case 2:
		afficherEtudiant(tab,n);
		break;
	case 3: 
	sauvegarder(tab,n);
	printf("donnez sauvegardez avec succes\n");
	break;
	
		case 4: 
	sauvegarder(tab,n);
	printf("fin du programme\n");
	break;
	default:
	printf("choix invalide\n");	
	
}
}while(choix!=4);	
	
	
	
	
	
	
	
	
	
	
	
	
	
	return 0;
}




























