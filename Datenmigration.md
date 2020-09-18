1. ASV Export starten und .ZIP Datei entpacken
1. ASV Daten importieren 

   ```powershell
   $data = Get-DataFromAsvXML -XMLPath [PFAD ZUR export.xml] -LongClassNames <$true Verwendet den langen Klassennamen | $false>
   ```

1. Schüler importieren (Testlauf)

   ```powershell
   Start-StudentMigration -data $data -AADUserOutput [PFAD FÜR NUTZERLISTE] -Suffix [Suffix für UPN] -WhatIf $true
   ```

1. Datei die für `AADUserOutput` angelegt wurde überprüfen

1. Schüler importieren

   ```powershell
   Start-StudentMigration -data $data -AADUserOutput [PFAD FÜR NUTZERLISTE] -Suffix [Suffix für UPN]
   ```

1. Leher importieren (Testlauf)

   ```powershell
   Start-TeacherMigration -data $data -AADUserOutput [PFAD FÜR NUTZERLISTE] -Suffix [Suffix für UPN] -ExemptListPath <Pfad für ausgenommene Lehrkräfte> -WhatIf $true
   ```

1. Datei die für `AADUserOutput` angelegt wurde überprüfen

1. Leher importieren

   ```powershell
   Start-TeacherMigration -data $data -AADUserOutput [PFAD FÜR NUTZERLISTE] -Suffix [Suffix für UPN] -ExemptListPath <Pfad für ausgenommene Lehrkräfte>
   ```

1. Klassen erstellen

   ```powershell
   Start-ClassMigration -data $data -Suffix [Suffix für UPN] -IncludeSeniors <$true, Klassen 11 & 12 werden aus ASV importiert | $false, Klassen 11 & 12 werden nicht aus der ASV importiert>
   ```