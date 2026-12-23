# Oasis – Glossar

| Begriff | Bedeutung |
|---|---|
| **Anbieter** | Unternehmen, das Ladekarten oder Lade-Apps mit eigenen Tarifen anbietet (EMP), z. B. EnBW mobility+. Kann zugleich Betreiber sein. |
| **Betreiber** | Unternehmen, das Ladepunkte betreibt (CPO, Charge Point Operator), z. B. IONITY. Nicht „Ladeanbieter“ nennen: Das lässt sich mit dem Anbieter verwechseln. |
| **Tarif** | Vertragsbedingungen eines Anbieters, z. B. „EnBW mobility+ S“: Grundgebühr, Preise und Blockiergebühr. Ein Eintrag in `tariffs.json`. |
| **Ladepunkt** | Stelle, an der ein Fahrzeug lädt (OCPI: EVSE). Kann mehrere Stecker haben, lädt aber nur ein Fahrzeug zugleich. |
| **EVSE-Operator-ID** | Kennung des Betreibers am Anfang der Kennung eines Ladepunkts, z. B. `DE*EBW`. |
| **Eigenes Netz** | Ladepunkte, deren EVSE-Operator-ID beim Tarif in `own_network_operator_ids` steht. |
| **Fremdnetz** | Ladepunkte aller anderen Betreiber, an denen der Tarif gilt (Roaming). |
| **Blockiergebühr** | Aufpreis pro Minute, wenn ein Fahrzeug den Ladepunkt zu lange belegt. |
| **Ad-hoc-Preis** | Preis beim Laden ohne Vertrag. Kein Tarif, steht nicht in Oasis. |
