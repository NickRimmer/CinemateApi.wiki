# Welcome to the CinemateApi wiki!
Here you are can find how use it. All samples in CinemateApiTest.

* MovieTests - test and samples all "movie" methods
* PersonTests - test and samples all "person" methods
* StatsTests - test and samples all "stats" methods
* AccountTests - test and samples all "account" methods

## Basic usage
    var cinemate = new CinemateApi.Cinemate(Constants.BaseUrl, Constants.ApiKey);

    //for example try get info about movie
    var cinemate = new CinemateApi.Cinemate(Constants.BaseUrl, Constants.ApiKey);
    var resultSearch = cinemate.Movie.GetSearch("Дживс и Вустер");
    var resultInfo = cinemate.Movie.GetInfo(resultSearch.Movie.First().Id);

CinemateApi.Cinemate hase auto delays (pause). For what? You cat read about it here: [cinemate.cc API Help](http://cinemate.cc/help/api/)

***
## That's all (=
Sorry for my english ~_~