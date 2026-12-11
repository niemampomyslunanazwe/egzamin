<!doctype html>
<html lang="pl">
    <head>
        <meta charset="utf-8">
        <title>Matura</title>
        <link rel="stylesheet" href="styl.css">
    </head>
    <body>
        <header>
            <h1>System informacji dla maturzystów</h1>
        </header>

        <aside>
            <img src="ma.jpg" alt="Matura"><br>
            <img src="tu.jpg" alt="Matura"><br>
            <img src="ra.jpg" alt="Matura">
        </aside>

        <section>
            <?php
            if (isset($_GET['id'])) {
                $id = $_GET['id'];
                echo "<h2>" . $_GET['imie'] . " " . $_GET['nazwisko'] . "</h2>";

                $polaczenie = mysqli_connect("localhost", "root", "", "matura");
                $wynik = mysqli_query($polaczenie, "SELECT arkusz.rok, arkusz.sesja, arkusz.przedmiot, wynik.punkty FROM arkusz JOIN wynik ON arkusz.symbol = wynik.symbol WHERE wynik.maturzysta_id = $id");
                
                while ($wiersz = mysqli_fetch_row($wynik)) {
                    echo "<h3>$wiersz[0] $wiersz[1]</h3>";
                    echo "<p>$wiersz[2]: $wiersz[3]</p>";
                }
                mysqli_close($polaczenie);
            }
            ?>
        </section>
    
        <section id="section2">
            <div class="bloki">
                <h4>Przedmioty</h4>
                <?php
                $polaczenie = mysqli_connect("localhost", "root", "", "matura");
                $wynik = mysqli_query($polaczenie, "SELECT DISTINCT przedmiot FROM arkusz");
                while ($wiersz = mysqli_fetch_row($wynik)) {
                    echo $wiersz[0] . " ";
                }
                mysqli_close($polaczenie);
                ?>
            </div>

            <div class="bloki">
                <h4>Lata</h4>
                <?php
                $polaczenie = mysqli_connect("localhost", "root", "", "matura");
                $wynik = mysqli_query($polaczenie, "SELECT MIN(rok), MAX(rok) FROM arkusz");
                $wiersz = mysqli_fetch_row($wynik);
                echo $wiersz[0] . " - " . $wiersz[1];
                mysqli_close($polaczenie);
                ?>
            </div>

            <div class="bloki">
                <h4>Najlepszy wynik</h4>
                <?php
                $polaczenie = mysqli_connect("localhost", "root", "", "matura");
                $wynik = mysqli_query($polaczenie, "SELECT AVG(wynik.punkty) AS Wynik FROM maturzysta JOIN wynik ON maturzysta.id = wynik.maturzysta_id GROUP BY maturzysta.id ORDER BY Wynik DESC LIMIT 1");
                $wiersz = mysqli_fetch_row($wynik);
                echo $wiersz[0] . "%";
                mysqli_close($polaczenie);
                ?>
            </div>

            <div class="bloki">
                <h4>Najgorszy wynik</h4>
                <?php
                $polaczenie = mysqli_connect("localhost", "root", "", "matura");
                $wynik = mysqli_query($polaczenie, "SELECT AVG(wynik.punkty) AS Wynik FROM maturzysta JOIN wynik ON maturzysta.id = wynik.maturzysta_id GROUP BY maturzysta.id ORDER BY Wynik ASC LIMIT 1");
                $wiersz = mysqli_fetch_row($wynik);
                echo $wiersz[0] . "%";
                mysqli_close($polaczenie);
                ?>
            </div>
        </section>

        <footer>
            <p>Stronę wykonał:</p>
        </footer>
    </body>
</html>
