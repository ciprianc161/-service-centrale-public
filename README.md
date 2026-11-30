# SERVICE CENTRALE

Aplicație React + TypeScript + Vite pentru documentație și service centrale termice.

## Pornire

```bash
npm install
npm run dev
```

## Bibliotecă tehnică offline

- Deschide secțiunea **Biblioteca tehnică** din meniul de jos.
- În fila **Importă PDF în biblioteca offline**, selectează marca, modelul și categoria.
- Selectează PDF-ul din Files/Fișiere și apasă **Salvează PDF-urile pe acest dispozitiv**.
- Fișierul este păstrat în IndexedDB în browserul dispozitivului și poate fi consultat fără internet după ce aplicația a fost încărcată și instalată/cache-uită.

Documentele locale nu sunt sincronizate între dispozitive. Păstrează copii originale ale PDF-urilor separat. Dacă se șterg datele browserului sau aplicația este deschisă într-un alt browser, documentele trebuie importate din nou.

## PWA / offline

Aplicația înregistrează `public/service-worker.js` și poate fi instalată pe ecranul principal din browser. Pentru comportament offline:
1. Deschide aplicația o dată cu internet.
2. Așteaptă să se încarce complet.
3. Instaleaz-o pe ecranul principal, dacă browserul oferă opțiunea.
4. Importă PDF-urile în biblioteca locală.

Service worker-ul cache-uiește shell-ul aplicației și resursele locale accesate. PDF-urile importate în IndexedDB sunt stocate separat.

## Documente tehnice

Catalogul din aplicație marchează documentele identificate public, dar acestea nu sunt incluse automat ca PDF-uri. Pentru utilizarea offline trebuie importate fișierele PDF originale. Folosește doar documente pe care ai dreptul să le deții și să le utilizezi. Confirmă întotdeauna modelul și revizia exactă a centralei/PCB înainte de a urma o schemă.
