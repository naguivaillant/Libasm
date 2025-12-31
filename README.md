# Libasm - @42Paris

Un projet d'introduction à l'assembleur **x86_64**. L'objectif est de réécrire plusieurs fonctions de la bibliothèque standard C (`libc`) directement en assembleur, en utilisant la syntaxe Intel.

> ⚠️ **Statut :** En cours de développement / Apprentissage des registres et de la stack.

## 🛠 Objectifs Techniques
- Comprendre le fonctionnement interne des **registres CPU** (rax, rdi, rsi, etc.).
- Manipuler la **pile (stack)** et les conventions d'appel (Calling Conventions).
- Utiliser les **appels système (syscalls)** directement.
- Gérer les sauts et les conditions (JMP, JE, JNE) pour les boucles et les branchements.

## 📚 Fonctions implémentées (ou prévues)
- `ft_strlen` (compter la longueur d'une chaîne)
- `ft_strcpy` (copier une chaîne)
- `ft_strcmp` (comparer deux chaînes)
- `ft_write` (appel système pour l'écriture)
- `ft_read` (appel système pour la lecture)
- `ft_strdup` (allocation mémoire et copie)

## 💻 Environnement & Compilation
- **Langage :** Assembleur x86_64
- **Syntaxe :** Intel
- **Compilateur :** `nasm`
- **Linker :** `gcc` pour lier les tests en C avec les fichiers objets `.o`.


# Compilation
nasm -f elf64 ft_strlen.s -o ft_strlen.o
gcc -Wall -Wextra -Werror main.c ft_strlen.o -o test_libasm
