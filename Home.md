Yoox - Swift RxSwift MVVM

In questo test è scritto in linguaggio Swift 2.3, è possibile installare i Pods con la versione 0.39.0

E' stata usata l'architettura MVVM principalmente per evitare il "Massive View Controller" tipico delle applicazioni iOS, ciò permette anche una migliore testabilità di oggetti specifici che, se scritti correttamente dovrebbero rispettare il Single Responsabilità Principle.

L'approccio Reactive pur essendo molto di moda in questo momento sta riscuotendo successo in applicazioni dove la gestione degli stati nell'applicazione diventa intricata e di difficile gestione. 

L'uso di Moya migliora la gestione del layer di rete e, grazie all'extension con RxSwift permette un facile parsing dei modelli ottenuti dalla rete.

Per lo scrolling è stata usata una extension che permette di generare un Observable che genera un segnale ogni qualvolta il content offset della scrollview sta per raggiungere la fine del contentSize. Sottoscrivendosi a questo observable è possibile quindi ricevere notifiche ogni qual volta si voglia far partire una nuova chiamata per aggiungere gli elementi al dataSource. Come si può notare con Rx il codice risulta ben comprensibile e di poche righe.

 