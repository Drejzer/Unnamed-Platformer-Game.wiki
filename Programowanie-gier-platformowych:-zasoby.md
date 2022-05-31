# Programowanie gier platformowych

## Artykuły onine

* kamera

    * "[Scroll Back: The Theory and Practice of Cameras in Side-Scrollers](https://docs.google.com/document/d/1iNSQIyNpVGHeak6isbP6AHdHD50gs8MNXF1GCf08efg/pub?embedded=true)", Itay Keren - twórca gry [Mushroom 11](http://mushroom11.com/) (2015); także [na Gamasutra](https://www.gamasutra.com/blogs/ItayKeren/20150511/243083/Scroll_Back_The_Theory_and_Practice_of_Cameras_in_SideScrollers.php)
    * "[Camera Logic in a 2D Platformer](https://www.gamasutra.com/blogs/JochenHeizmann/20171127/310386/Camera_Logic_in_a_2D_Platformer.php)", Jochen Heizmann (2017), na Gamasutra

* konstrukcja planszy
    * "[The guide to implementing 2D platformers](http://higherorderfun.com/blog/2012/05/20/the-guide-to-implementing-2d-platformers/)", Rodrigo Monteiro (2012) - cztery sposoby konstrukcji plansz: siatka (tylko), siatka (gładkie przejścia), bitmapa, wektorowe

* fizyka: ruch postaci, wykrywanie kolizji itp. oraz grafika
    * "[Game Mechanic Explorer](https://gamemechanicexplorer.com/)", John Watson (2018?) - ruch z przyspieszaniem i zwalnianiem, podwójny skok, itp.; przykłady w HTML5+JavaScript, z wykorzystaniem biblioteki Phaser
    * "[Game::Collisions v0.1 – Fast 2D collision detection](http://www.wumpus-cave.net/2018/10/28/gamecollisions-v0-1-fast-3d-collision-detection/)", Timm Murray (2018) - używa mechanizmu AABB (Axis-Aligned Bounding Box) do zgrubnego wykrywania kolizji; napisany w Perl
    * "[Introductory Guide to AABB Tree Collision Detection](https://www.azurefromthetrenches.com/introductory-guide-to-aabb-tree-collision-detection/)", James Randall (2015) - przykładowy kod w C++
    * "[Essential Math for Games Programmers](http://www.essentialmath.com/tutorial.htm)", Jim Van Verth i Lars Bishop (2015) - linki do slajdów z konferencji GDC 2015 i wcześniejszych, książka (bez darmowej wersji online) z [kodem źródłowym](https://github.com/jvanverth/essentialmath)
    * "[Designing a physics engine](https://blog.winter.dev/2020/designing-a-physics-engine/)" on Winter's Blog (2020) - równania ruchu, wykrywanie kolizji i reakcja na kolizje

* pętla gry
    * "[Why You Should be Using Time-based Animation and How to Implement it](http://blog.sklambert.com/using-time-based-animation-implement/)", blog HTML5 Gamer: JavaScript and HTML5 Game Development, Steven Lambert (2013) - frame-based, time-based, improved time-based animation
    * rozdział [Game Loop](http://gameprogrammingpatterns.com/game-loop.html) w "[Game Programming Patterns](http://gameprogrammingpatterns.com/)", Robert Nystrom (2014) - stały krok bez synchronizacji, stały krok z synchronizacją (ustalone maksymalne FPS), zmienny krok (i jego problemy), stały krok czasowy obliczeń ze zmiennym krokiem renderowania

* tricki
    * "[Tutorial: How to Make a Great 2D Platformer](http://www.lessmilk.com/tutorial/great-platformer)", na Lessmilk - Learn to Make Games - parę trików wizualizacji (ruchu, śmierci postaci, dobranie dźwięków)

* AI - sztuczna inteligencja
    * "[The Total Beginner's Guide to Game AI](https://www.gamedev.net/articles/programming/artificial-intelligence/the-total-beginners-guide-to-game-ai-r4942/)", Ben Sizer (2013) - drzewa decyzyjne, maszyny stanów, itd.
Georgios N. Yannakakis and Julian Togelius, "[Artificial Intelligence and Games](http://gameaibook.org/)" (2018), Springer - na stronie link do [PDF](http://gameaibook.org/book.pdf)
    * "[Game AI Pro](http://www.gameaipro.com/)", m.in. slajdy do prezentacji algorytmu JPS+ znajdowania ścieżek, pełna wersja Game AI Pro 2 (2015) oraz Game AI Pro (2013)
    * "[Teaching an AI to play a simple game using Q-learning](https://www.practicalai.io/teaching-ai-play-simple-game-using-q-learning/)", Soren D. (2017) - prosty algorytm uczenia maszynowego ze wzmocnieniem (reinforcement learning)
    * [The AI Programmer's Bookshelf: A list of useful books for game AI programming](http://alumni.media.mit.edu/~jorkin/aibooks.html), Jeff Orkin

* tworzenie gier (ogólnie)
    * "[Game Programming Patterns](http://gameprogrammingpatterns.com/)", Robert Nystrom (2014) - w tym darmowa [wersja web](http://gameprogrammingpatterns.com/contents.html)
        * rozdział [Game Loop](http://gameprogrammingpatterns.com/game-loop.html) - stały krok bez synchronizacji, stały krok z synchronizacją (ustalone maksymalne FPS), zmienny krok (i jego problemy), stały krok czasowy obliczeń ze zmiennym krokiem renderowania
    * "[Version control: Effective use, issues and thoughts, from a gamedev perspective](https://plas.mat.umk.pl/moodle/Version%20control:%20Effective%20use,%20issues%20and%20thoughts,%20from%20a%20gamedev%20perspective)", Ashley Davis (2016)

* Q & A
    * [How do we convey scale in 2D games?](https://gamedev.stackexchange.com/questions/179039/how-do-we-convey-scale-in-2d-games)

* zawartość gry / projektowanie gry
    * "[Designing game narrative](http://hitboxteam.com/designing-game-narrative)", Terrence Lee (2013) - opowiadanie historii z wykorzystaniem interaktywności
    * Riot Games’ [Game Design Curriculum](https://www.riotgames.com/en/urf-academy/curriculum-guide) - an entry-level course that teaches high school students the fundamental elements of game design using a framework and interactive workshops created by Riot Games' game designers

* listy książek
    * [Books For Game Developers](http://mrelusive.com/books/books.html)
    * "[Books I had to read to develop a game engine](https://www.haroldserrano.com/blog/books-i-used-to-develop-a-game-engine)", Harold Serrano (2018)
    * [Game Engine Black Books](https://fabiensanglard.net/gebb/index.html): Wolfenstein 3D, Doom by Fabien Sanglard (2019), free PDF

* różne
    * lista artykułów [o tworzeniu gry Vagabond](https://pvigier.github.io/tag/vagabond/), Pierre Vigier (2019-2020) - generowanie map i lochów, wzorzec Entity-Component-System, OpenGL, silnik gry, wybór biblioteki GUI, itp.