Deck Constructor

![](https://github.com/Feddex/Blackjack/blob/master/Diagrammen/Sequence_Diagram/Deck/SeqDeck.PNG)

fillDeck()

Hier wordt er over de enumeraties geloopt om zo het deck op te bouwen.
![](https://github.com/Feddex/Blackjack/blob/master/Diagrammen/Sequence_Diagram/Deck/SeqDeckFill.PNG)

shuffleDeck()

Deze roept de Collections class op om de kaarten in een random volgorde te steken.

![](https://github.com/Feddex/Blackjack/blob/master/Diagrammen/Sequence_Diagram/Dealer/SeqDeckShuffle.PNG)

drawCard()

Hier neemt hij een kaart van de ArrayList geeft deze terug 
en verwijderd de kaart die je genomen hebt van de lijst.

![](https://github.com/Feddex/Blackjack/blob/master/Diagrammen/Sequence_Diagram/Deck/SeqDeckDrawCard.PNG)

removerCard(Card card)

Deze methode verwijderd de geselecteerde kaart van het deck
Wordt gebruikt in drawCard() om de geselecteerde kaart te verwijderen van de lijst.

![](https://github.com/Feddex/Blackjack/blob/master/Diagrammen/Sequence_Diagram/Card/SeqDeckRemoveCard.PNG)