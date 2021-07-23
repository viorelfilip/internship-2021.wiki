Pentru cei care doriți să vă ocupați de validări, la pagina register, în fisierul .ts, în funcția registerMe() din consultant am implementat un exemplu simplu, care verifică dacă parola și confirmarea parolei sunt aceleași. În cazul în care nu sunt, este afișat un mesaj de eroare. Sper să vă ajute. Las mai jos codul comentat.

if (this.model.password === this.confirmation.password){	//verifica daca parola modelului este aceeasi cu parola confirmarii
      
	//daca da, se va executa codul de logare in aplicatie
      
    }else{
      this.error = "Invalid password confirmation";

	//altfel, am un string denumit error, care va lua valoarea mesajului pe care vreau sa-l afisez pe pagina in rosu
    }


In fisierul html, voi avea linia:
<div style="color : red" *ngIf='error'>{{error}}</div>

O pun unde vreau sa imi fie afisat stringul error, a carui valoare i-am dat-o in else-ul de mai sus.


