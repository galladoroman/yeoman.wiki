```html

-Página html

Ciudad:  <input type="text" ng-model="city">	
<button type="button" class="btn btn-primary" ng-click="meteo('Manises')">Temperatura ºC</button>
<p>This is the mapa view.{{mitemperatura}}</p>


-Archivo javascript

angular.module('zapatosApp')
  .controller('MapaCtrl', function ($scope, $http) {

  	$scope.meteo = function(ciudad){
  		alert(ciudad);
  		alert($scope.city);
  	}
   
   $http.get('http://api.openweathermap.org/data/2.5/weather?q=Manises,uk&units=metric&appid=2de143494c0b295cca9337e1e96b00e0')
        .success(function(data) {
            $scope.localidad = data.name;
            $scope.temperatura = data.main.temp;
            $scope.presion = data.main.pressure;
            $scope.presion = data.main.humidity;
            $scope.mitemperatura = data.name + '  ' + data.main.temp + ' ºC '
              +  data.main.pressure + '      ' + 'milibares ' +  data.main.humidity + '      ' + '% humedad';
        })           
        .error(function(data, status, headers, config) {
            console.debug(data, status, headers, config);
        }); 
  });
```