Pentru cei care doresc să se ocupe de validări pentru pagina de login și register, în pagina de register din consultant am făcut un exemplu care verifică dacă parola introdusă inițial este aceeași cu cea din confirmare. Las mai jos codul comentat.

if (this.model.password === this.confirmation.password){	//verifica daca parola modelului este aceeasi cu parola confirmarii
      
	//daca da, se va executa codul de logare in aplicatie
      
    }else{
      this.error = "Invalid password confirmation";

	//altfel, am un string denumit error, care va lua valoarea mesajului pe care vreau sa-l afisez pe pagina in rosu
    }


In fisierul html, voi avea linia:
<div style="color : red" *ngIf='error'>{{error}}</div>

O pun unde vreau sa imi fie afisat stringul error, a carui valoare i-am dat-o in else-ul de mai sus.