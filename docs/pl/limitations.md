# MetalHunt: ograniczenia

Utrzymywane przez dewelopera (lapnito.cz s.r.o.). Sprawdzone w sklepach 2026-11-27.

## Czego MetalHunt nie znajdzie?

MetalHunt nie znajdzie złota, srebra, miedzi, aluminium ani mosiądzu. Magnetometr telefonu reaguje tylko na materiały ferromagnetyczne: żelazo, stal i nikiel. Według opisu w Google Play żadna aplikacja na żadnym telefonie nie znajdzie pozostałych metali.

## Czy MetalHunt wykrywa drewniane belki?

Samego drewna nie. README wyjaśnia, że drewno nie jest magnetyczne, więc drewniana belka jest widoczna tylko dzięki stalowym gwoździom, wkrętom lub łącznikom, które w niej tkwią.

## Czy MetalHunt mierzy, jak głęboko coś jest?

Nie. MetalHunt mierzy natężenie pola magnetycznego, a nie głębokość. Silny odczyt może pochodzić od małego przedmiotu tuż pod powierzchnią albo od dużego, który jest głębiej.

## Czy MetalHunt jest urządzeniem zapewniającym bezpieczeństwo?

Nie. Według opisu w Google Play MetalHunt nie jest urządzeniem medycznym ani urządzeniem zapewniającym bezpieczeństwo, i jest tam napisane: przed wierceniem zawsze sprawdź wynik porządnym wykrywaczem ściennym.

## Czy MetalHunt sprawdzi, czy przewód jest pod napięciem?

Nie. Przewód miedziany nie jest ferromagnetyczny, a samo README mówi, że odczyt EMF jest przybliżony i nie zastępuje porządnego próbnika napięcia. Do wszelkich prac elektrycznych używaj próbnika napięcia.

## Kiedy odczyt MetalHunt jest niewiarygodny?

- Przed kalibracją. Dopóki aplikacja nie potwierdzi ósemki, odczyt może wskazać znalezisko na pustym stole.
- W Wall Map przy nierównym tempie. Wall Map jest w wersji beta i dzieli wiersze według czasu, a nie odległości.
- Z magnetycznym etui lub magnesem w pobliżu telefonu. Według README to nasyca czujnik, a aplikacja pokazuje ostrzeżenie o nasyceniu.
- Przy stali nierdzewnej. README podaje, że bywa wykrywalna tylko czasami, zależnie od gatunku.
- Na niektórych telefonach z Androidem. Według README dokładność magnetometru różni się między urządzeniami z Androidem.

## Jak czytać wyniki EMF Inspector?

EMF Inspector pokazuje odczyt pola magnetycznego obok typowego, opublikowanego zakresu dla urządzenia. To porównanie, a nie ocena zdrowotna; MetalHunt nie jest urządzeniem medycznym.

## Kiedy lepiej użyć innego narzędzia?

- Przed wierceniem: porządny wykrywacz ścienny, jak mówi opis w sklepie.
- Do złota, srebra lub innych metali nieżelaznych: README wskazuje wykrywacz metali z indukcją impulsową.
- Do przewodów pod napięciem: próbnik napięcia.

Co aplikacja potrafi, opisują [funkcje](features.md).
