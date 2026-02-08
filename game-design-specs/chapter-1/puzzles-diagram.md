```mermaid
flowchart TD
  %% Chapter I — "La ciudad celebra" (Puzzle Structure)

  start([Inicio Capítulo I]) --> A1[1. Acceder a la plaza / procesión]
  A1 --> A2[2. Primer encuentro: hablar con Sócrates]
  A2 --> A3[3. Observar la mancha, nadie reacciona]

  %% Ritual & distraction block
  A3 --> B0{Bloque Ritual: elegir enfoque}
  B0 --> B1[4. Distraer al sacerdote]
  B0 --> B2[5. Convencer al guardia / conseguir acceso]
  B1 --> B3[6. Entrar al área del altar]
  B2 --> B3
  B3 --> B4[7. Notar: cuchillo ceremonial demasiado limpio]
  B3 --> B5[8. Conseguir objeto ritual menor , cinta/ofrenda/sello]

  %% Contradictions block (non-linear)
  B4 --> C0{Bloque Contradicciones - se puede en cualquier orden}
  B5 --> C0

  C0 --> C1[9. Hablar con Actor con máscara]
  C0 --> C2[10. Seguir al Actor / encontrarlo sin máscara]
  C0 --> C3[11. Interactuar con Esclavo limpiador]
  C0 --> C4[12. Confrontar a Ciudadano orgulloso - con observación incómoda]

  %% Dependencies inside contradictions
  C1 --> C5[13. Notar contradicción temporal - relato imposible]
  C2 --> C5
  C3 --> C6[14. Obtener detalle físico: trapo / olor / agua manchada]
  C4 --> C7[15. Obtener pista social: nombre / rango / nadie vio nada]

  %% Closing
  C5 --> D1[16. Volver a la plaza]
  C6 --> D1
  C7 --> D1

  D1 --> D2[17. Cutscene: el festival continúa]
  D2 --> END([18. Descubrimiento del cadáver / Fin Capítulo I])

  %% Optional note nodes (not puzzles, but clarifiers)
  classDef note fill:#f6f6f6,stroke:#999,stroke-dasharray: 3 3,color:#333;
  N1[[Flags sembrados: knife_cleaned, stain_seen, actor_contradiction]]:::note
  B4 -.-> N1
  C5 -.-> N1
```