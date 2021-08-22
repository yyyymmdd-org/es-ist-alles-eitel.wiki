# Es ist alles eitel.

### 1. Einleitung
Diese Arbeit ist eine Erkundung dessen, was es Wert ist zu vergessen – oder vielleicht auch nicht. Das aus einer endlosen Anzahl von Einzelfragmenten bestehende Werk veranschaulicht die Dystopie des Verfalls sowie die Subjektivität des Sammelns: Eine Sammlung über unbrauchbare Magnetbandarchive der NASA, Patientenakten der Alcor Life Extension Foundation und computergenerierte Gesichter – ein Panoptikum des Hinterlassenen.

In einer Mischung aus journalistischer Recherche und gestalterischer Meditation entsteht ein Mikrokosmos skurriler und vergangener Zeitdokumente – eine Lektüre im Zwiespalt zwischen Obsoleszenz und Bewahrung. Die Verknüpfung privater Einzelsammlungen bildet eine rhizomartige Struktur ohne erkennbaren Start- und Endpunkt mit immerwährenden Wachstumspotenzial. Die Einzeldokumente weisen Lücken in ihrer Zusammenstellung und Ausführlichkeit auf und machen eine nähere Betrachtung des Originals somit zu einem vergnüglichen Zeitvertreib. 

Dieser Text dokumentiert verwendete Standards für die Erstellung der Sammlung. Die Verwendung und Einhaltung der gegebenen Leitlinien ermöglicht den Sprung von einem Mikrokosmos des Individuum zu einem Makrokosmos des Kollektivs, einem weiteren Whole Earth Catalog. 

### 2. Modellaufbau
Der modellarische Aufbau eines Inhaltsfragments besteht im Wesentlichen aus drei Grundbausteinen, welche medienabhängig erweitert oder adaptiert werden. Jedes Dokument erhält einen Titel der entweder dem Originaltitel entspricht oder in einer abgewandelten Form den wesentlichen Inhalt repräsentiert. Zusätzlich sollte stets eine Form eines Autors oder einer sonstigen schaffenden Person sowie ein kennzeichnendes Datum angegeben werden. Weitere Informationen wie Ortsangaben können bei Bedarf und inhaltlicher Relevanz hinzugefügt werden. Nebst des sichtbaren Titels ist ein zusätzlicher YAML Bereich in den Markdown der digitalen Kopie für die Pflege von Metadaten vorgesehen.

Die Platzierung des Inhalts orientiert sich grundsätzlich an der Formatierung des Originals. Layoutabweichungen aufgrund der fehlenden Kompatibilität von Markdown/HTML sind dabei in Kauf zu nehmen, können jedoch in der physischen Publikation angeglichen werden. Besteht eine Relation zwischen zwei Dokumenten, so besteht die Möglichkeit einen typografisch abgesetzten Verweis eingerückt zum Text des Originals zu platzieren. Dieser sollte grundsätzlich an einer thematisch passenden Stelle platziert werden und ist wie ein Einschub in den Text zu behandeln, sodass beispielsweise ein Verweis am Ende eines Absatzes unmittelbar an diesen grenzt und lediglich eine Leerzeile nach dem Verweis beide Absätze voneinander trennt. Auch hierbei sind je nach Layout Abwandlungen möglich, jedoch spärlich zu benutzen.

Zudem erhält jedes Fragment einen Quelleneintrag im Appendix der Arbeit. Dieser setzt sich nach den zwei aufgeklappten Buchseiten und dessen medialer Nutzung zusammen. So werden jegliche Bildquellen auf der linken und jegliche Textquellen auf der rechten Seite platziert. 

### 3. Verweissystem
Für die Verknüpfung einzelner Dokumente zu übergreifenden Narrativen wird ein elfstelliges Verweissystem verwendet. Dieses verortet ein Fragment innerhalb der physischen Publikation anhand folgender Parameter: **Position (←), Sequenz (A), Seitenzahl (8) und Medium (A.Bild.Text)** 
Darüber hinaus wird der Titel des Fragments in Vollschreibweise oder Kurzform bei Textdokument, beziehungsweise eine Bildbeschreibung als Zusatz angegeben. Dieser soll neben dem thematischen Vorgriff aber vor allem eine vereinfachte Quellensuche ermöglichen und sollte daher (soweit gegeben) möglichst aussagekräftige Metainformationen wie Autor, Veröffentlichungsdatum, Ort o.Ä. vorweisen.

### 4. Forking
Wird die vorliegende Sammlung geforked, so wird eine identische Kopie des Repositories in dem Namespace des jeweiligen Benutzers erstellt. Dieses steht in keiner Abhängigkeit zu dem Original Repository, welche eine gelöste Bearbeitung und Erstellung einer eigenen "privaten" Sammlung ermöglicht. Beide Repositories können allerdings über eine Pull-Request an den Autor zusammengefasst und gemerged werden. Somit steht dem Autor eine redaktionelle und kuratorische Rolle zu, die ebenfalls über den Gehalt externer Inhalte waltet. Aus dem Zusammenführen mehrerer Archive unter Berücksichtigung der zuvor beschriebenen Standards eröffnet sich das Potenzial einer sich immer wandelnden und wachsenden Sammlung obsoleter popkultureller Inhalte der Internet-/Erinnerungskultur. 

### 5. Release Model
Neben der Funktion als Versionierungssystem bietet GitHub die Möglichkeit bestimmte Momentaufnahmen des Repositories als Release zu archivieren. So können größere Veränderungen des Systems oder der Inhalte zeitlich fixiert und somit vergleichbar gemacht werden. Die Releaseversion des Repositories ist zudem verknüpft mit dem Publizieren einer Kleinauflage physischer Kopien der Dokumente.

### 6. Physische Komponente
Als physisches Archival und haptisches Zeitdokument wird zusätzlich zur Erstellung eines Releases eine neue Auflagenummer der Arbeit publiziert. Diese kann je nach Auflagenhöhe, Thematischem Schwerpunkt und Umfang in ihrer Umsetzung schwanken, sodass sich diese von Auflage zu Auflage auch in ihrer Materialität unterscheiden. Über einen automatisierten Workflow soll aus den Markdown Dateien des Repositories möglichst ohne menschlichen Eingriff eine Kopie der Inhalte im PDF-Format erstellt werden. Die händische Nachbearbeitung und Lektorierung der Inhalte bietet jedoch die Möglichkeit das Layout jedes Einzelfragments auf dessen Lesbarkeit zu überprüfen und ggf. anzupassen.

