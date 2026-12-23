# Changelog

## 0.2.4 — 2026-12-23

- Sans module configuré, la page du plugin explique quoi faire au lieu
  d'afficher « Aucun module actif n'est configuré », qui passait pour une
  panne. La documentation le précise aussi.

## 0.2.3 — 2026-11-16

- Arrêt du démon : un module injoignable ne fait plus attendre dix secondes
  sa réponse à la demande de déconnexion, et n'écrit plus deux traces d'appel
  en erreur dans le journal. Avec deux modules injoignables, l'attente
  dépassait le délai d'arrêt et le démon était tué.

## 0.2.2 — 2026-10-21

- Arrêt du démon propre : il reçoit SIGTERM et a jusqu'à dix secondes pour
  fermer ses sessions avec les modules et son port d'ordres avant un
  kill -9. Au redémarrage, le nouveau démon attend (cinq secondes au plus)
  que ce port soit libéré.

## 0.2.1 — 2026-10-20

- Le point d'entrée appelé par le démon n'accepte plus que la clé API du
  plugin : la clé personnelle d'un utilisateur Jeedom y donnait aussi accès.
- Version d'aioesphomeapi figée (46.5.0) : une réinstallation des
  dépendances ne peut plus casser le démon par une nouvelle version.

## 0.2 — 2026-10-18

- Un refus HTTP 403 (page d'Apache en incident) n'abandonne plus le lot de
  valeurs : il est conservé et renvoyé, comme un 502, 503 ou 504. Le plugin
  répond 401 pour une mauvaise clé, qui reste un refus définitif.
- L'attente entre deux essais d'envoi double à chaque échec (10 s, puis
  jusqu'à 60 s au plus).

## 0.1 — 2026-09-25

- Première version : connexion par l'API native chiffrée et découverte des
  entités.
- Composants pris en charge : capteurs, capteurs binaires et textes,
  interrupteurs, boutons, nombres, listes, textes modifiables, lumières
  (luminosité, couleur, température, effets), volets, vannes, ventilateurs,
  serrures, thermostats, sirènes, événements, centrales d'alarme, dates et
  heures.
