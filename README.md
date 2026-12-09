# Sisteme de Operare – Capitolul 9: Comunicarea interproces prin socluri

**1.** Rescrieți temele practice de la lucrarea anterioară folosind comunicarea prin socluri.
În `ex01`: programele server și client de la Capitolul 7, Problema 1 (serverul scrie mesajele în fișier ca `<pid_client>:<mesaj_client>` și îi trimite fiecărui client `nr_tot` și `nr_crt`; clientul afișează prompterul `<nr_tot>:<nr_crt>:` și se termină la o linie vidă; serverul se oprește când nu mai e niciun client).

**2.** Rescrieți serverul de fișiere (Capitolul 7, Problema 3: comenzile `OPEN`, `CLOSE`, `WRITE`, `READ`, `SEEK`, `TELL`) cu socluri, astfel încât acesta să creeze câte un proces fiu pentru servirea fiecărui client.

**3.** Modificați programele de la punctul 2 astfel încât să folosească două canale de comunicație, unul de comenzi și altul de date.

## Compilare și rulare

Serverul într-un terminal, clientul (sau mai mulți) în alte terminale:

```bash
cd ex01
gcc -Wall server.c -o server
gcc -Wall client.c -o client
./server          # terminalul 1
./client          # terminalul 2 (si 3, 4 ...)
```

Clientul se conectează la `127.0.0.1` (acest calculator). Dacă serverul nu pornește cu `bind: Address already in use`, portul e încă ocupat de o rulare anterioară: așteaptă câteva secunde sau folosește `SO_REUSEADDR`.
