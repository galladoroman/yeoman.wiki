```html


<p><b>Nombre:</b></p> <p><b><input type="text" ng-model="nombre"></b></p>
<p><b>Correo:</b></p> <p><input type="text" ng-model="correo"></p>
<p><b>Teléfono:</b></p><p> <input type="text" ng-model="telefono"></p>
<button type="button" class="btn btn-primary" ng-click="enviar()">Enviar</button>

<p style="color:red"><b>Tu nombre es {{minombre}}</b></p>


-javascript

'use strict';

/**
 * @ngdoc function
 * @name zapatosApp.controller:ContactoCtrl
 * @description
 * # ContactoCtrl
 * Controller of the zapatosApp
 */
angular.module('zapatosApp')
  .controller('ContactoCtrl', function ($scope) {
   
   $scope.enviar = function(){
   	
   	$scope.minombre = $scope.nombre + '  ' + $scope.correo + ' ' + $scope.telefono;
   }
  });
