## Wiki - Homepage

### În acest wiki vom trece prin procesul de dezvoltare al aplicației:
* Backlog, disponibil [aici](https://github.com/ablocku/VotingApp/projects/1);
* [User stories](https://github.com/ablocku/VotingApp/wiki/User-Stories);
* UML: [->](https://github.com/ablocku/VotingApp/blob/main/docs/plan/MicrosoftTeams-image%20(1).png);
* Source control: Github, toate commit-urile si branch-urile fiind disponibile pe [pagina principală](https://github.com/ablocku/VotingApp);
* Teste automate: -de completat-;
* Bug reporting: -cand vor aparea-;
* Pentru meet-uri am folosit Microsoft Teams;
* Design Patterns: am utilizat designul "Model-View-ViewModel" with Clean Arhitecture:
  * Presentation - Layout-ul aplicației care comunică cu AndroidViewModel
  * Domain - Comunicarea între AndroidViewModel și bazele de date prin Repository, Mediator și UseCases
  * Data - Bazele de date cu Modelele(Entitățile)