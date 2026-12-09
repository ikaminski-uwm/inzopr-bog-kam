# Wymagania wersji 1.1
Kolejność: F06 przed F07, bo dodaje krytyczną funkcjonalność.
## F06 - widok wszystkich maszyn w bazie
- Potrzeba i źródło: Obecnie zmiana obsługiwanej maszyny wymaga zmiany configu, co nie jest akceptowalne już przy więcej niż jednej 
- Użytkownik: jako obsługa maszyn chcę kontrolować zawartość maszyn, aby utrzymać ją w przewidywanym zakresie.
- W zakresie: Możliwość wyświetlenia zawartości każdej maszyny i edytowania wybranych.
- Poza zakresem: Obsługa dwóch maszyn w jednym oknie.
- Powiązanie z architekturą: Funkcjonalność jest dostępna w modelu, widok musi ją jedynie zaimplementować.
- Zależność od drugiej funkcji: F01, F02.
| Kryterium | Stan początkowy | Działanie | Oczekiwany wynik |
| F07-K1 typowy | Użytkonik uruchamia program | Zmienia z poziomu interfejsu wyświetlaną maszynę | Ekran interakcji tyczy się teraz wybranej maszyny |
| F07-K2 błędny | Użytkonik uruchamia program | Użytkonik wybiera maszynę o nieistniejącym id | Wyświetlana maszyna się nie zmienia |
| F07-K3 brzegowy | Użytkonik uruchamia program| Użytkonik bardzo szybko zmienia maszyny. | Na następnym odświeżeniu program po raz kolejny rysuje zawartość, aby upenić się, że informacje w widoku są zgodne z id, na którym operuje obecnie program |
