# Tauler d'aula

Grups a l'atzar, plànol d'aula i observació amb semàfor, a partir d'una llista de Google Sheets.
👉 https://jchoucin-creator.github.io/gestioaula/tauler-aula/

**Privacitat:** els noms i les observacions no es desen ni s'envien enlloc. En tancar la pestanya, desapareixen. Només el banc de rúbriques, que no té dades de l'alumnat, queda guardat al navegador.

## 1. Fer els grups

1. Copia la columna de noms de Sheets, amb la columna de codis si en tens, i enganxa-la a **Llista de noms**.
2. Tria **Nombre de grups** o **Persones per grup**.
3. Prem **Fes els grups**. Cada clic fa un repartiment nou.

- **Retocar:** arrossega un nom a un altre grup, toca'n dos per intercanviar-los o clica el nom d'un grup per canviar-lo.
- **Presentació:** hi poses el títol i la classe (per exemple, «1r ESO B»). La resta d'opcions són a *Més opcions*: el nom dels grups, el format dels noms, girar «Cognoms, Nom», el portaveu i l'ordre.
- **El NIA,** si l'enganxes, no es mostra mai, però surt a l'Excel.

## 2. Codis de condició

Escriu-los en una columna al costat dels noms. Mai no surten a la pantalla ni a les exportacions.

| Codi | Efecte |
|---|---|
| `S1`, `S2`… | Separar: els que tenen el mateix codi van a grups diferents |
| `J1`, `J2`… | Junts: els que tenen el mateix codi van al mateix grup |
| `V1`, `V2`… | Veu o categoria: grups barrejats i equilibrats, o grups separats per veu (selector *Veus*) |
| `A` | Absent: no entra als grups. Si arriba tard, esborra-li la `A` |

- Si un alumne té més d'un codi, posa'ls a la mateixa cel·la separats per un espai: `V1 S2`.
- Si escrius a mà al quadre de l'eina, separa el nom del codi amb una barra: `Anna Ferrer | S1`.
- No facis servir `+1` ni `-1`, perquè Sheets els converteix en números.
- Un requadre sota la llista indica si les condicions es compleixen (✓) o si n'hi ha alguna impossible o trencada (⚠).

## 3. Plànol d'aula

El botó **Plànol d'aula** mostra els grups com a taules. Arrossega cada grup per la capçalera fins al seu lloc. Si tornes a barrejar amb el mateix nombre de grups, les taules no es mouen.

## 4. Observació (semàfor)

1. Prem **Observació**. Tothom comença en **AN**.
2. Escriu l'activitat i la data. Si vols, tria una **rúbrica**: un criteri i un indicador per nivell.
3. Els botons **Tot el grup** posen el mateix nivell a tots els membres. Toca un nom per matisar-lo o marcar-lo com a **Absent**.
4. **Desa l'activitat i comença'n una altra:** cada activitat o criteri serà una columna a l'exportació.

| AE | AN | AS | NA | Absent |
|---|---|---|---|---|
| 4 | 3 | 2 | 1 | buit |

**Banc de rúbriques:** fes un full amb les columnes *Nom · Criteri · AE · AN · AS · NA*. El pots publicar al web en CSV i enganxar-ne l'adreça (només a GitHub), o bé copiar-ne les files dins de l'eina.

## 5. Exportar

| Botó | Què fa |
|---|---|
| **Desa o imprimeix** | Imatge PNG o PDF A4 dels grups o del plànol |
| **Copia notes per a Sheets** | Revisió alfabètica i després còpia només de les notes en números. Enganxa-les a la cel·la del primer alumne |
| **Imprimeix (PDF)** (des de la revisió) | Llista de notes o graella de rúbrica |
| **Descarrega Excel** | Una fila per alumne i una columna per activitat |
| **Amaga la configuració** | Plega la barra lateral per projectar |

Si les notes s'han d'enganxar a un full de Sheets, comprova que el full també estigui en ordre alfabètic per cognoms.

---

📖 **Guia completa:** [guia-completa.md](guia-completa.md), amb tots els detalls (avisos de condicions, banc de rúbriques, publicació a GitHub Pages).

Codi sota llicència [MIT](https://opensource.org/licenses/MIT).
