Det jag lärde mig im containersäkerhet är att det inte bara är att bygga. 
Jag lärde mig också att det finns verktyg för att kontrollera, som trivy.
Man måste också se till att konfigurera den på rätt sätt, tex att det inte är onödigt stort, att det inte är gamla verisioner och att den inte kör som root.

SBOM är viktig för att den ser och listar allt innehåll i en container och det gör de enklare att förstå vad som finns och hitta möjliga sårbarheter.

Policy enforcement i k8s förändrar arbetet på så sätt att det stoppar dåliga deployments automatiskt. Saknas label? Kör som root? Synd, gör om gör rätt.
Detta gör att risken för misstag minimeras och arbetet blir mer strukturerat.
