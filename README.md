# OverRide — Exploitation Binaire Avancée (64 bits)

Suite directe du projet **RainFall**, axée sur l'exploitation de binaires **ELF 64 bits** et le contournement de mécanismes de protection modernes sous Linux.

### Compétences mises en œuvre
- **Analyse statique & dynamique :** désassemblage de fonctions critiques, lecture de la convention d'appel System V AMD64 (`RDI`, `RSI`, `RDX`, `RCX`) et inspection de la pile sous **GDB**.
- **Vulnérabilités mémoire :** dépassements de tampon 64 bits, dépassements d'entiers (*Integer Overflows*), corruption de structures allouées dynamiquement et *Return-to-libc* (`ret2libc`).
- **Automatisation d'exploits :** génération de charges utiles structurées (*payloads*) avec alignement mémoire 16 octets.

### Stack & Outils
<kbd>C</kbd> <kbd>Assembly x86-64</kbd> <kbd>GDB</kbd> <kbd>Objdump</kbd> <kbd>Python</kbd> <kbd>Linux</kbd>
