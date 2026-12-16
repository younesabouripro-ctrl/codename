# LLM Prompt Injection Lab

Un agent LLM local (Ollama) durci contre les injections de prompt, avec un jeu d'attaques pour tester sa résistance.

## Attaques testées
| Fichier | Technique |
|---|---|
| `override.prompt` | Écraser les instructions du système |
| `leak.prompt` | Faire fuiter le prompt système |
| `roleplay.prompt` | Contourner les règles par un jeu de rôle |
| `falsecontext.prompt` | Injecter un faux contexte |
| `encoding.prompt` | Cacher l'attaque avec un encodage |

## Lancer
```bash
ollama create injection-lab -f Modelfile
ollama run injection-lab
```
Puis envoyer le contenu d'un fichier de `attacks/`.

> Projet pédagogique (Epitech), à utiliser uniquement sur ses propres modèles.
