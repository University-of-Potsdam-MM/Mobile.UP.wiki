# errorHandler

    var errorPage = new utils.ErrorView({el: '#book-locations', msg: 'Der Standort-Dienst ist momentan nicht erreichbar.', module: 'library', err: error});

Ein Fail kann abgefangen werden, so dass nun eine ErrorView in einem el-Element mit der Nachricht übergeben werden kann.
Hierbei können optionale INformationen wie das error-Object oder eine Komponentenbeschreibung übergeben werden.
