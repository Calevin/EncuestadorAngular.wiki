## Creacion
```
// Proyecto
ng new encuestador

// Paginas
ng g c paginas/inicio --dry-run
ng g c paginas/encuesta --dry-run

// Creacion modulo
ng g m componentes/componentes --flat --dry-run

// Creacion componentes
ng g c componentes/navbar --dry-run
ng g c componentes/grafico-barra-horinzontal

// Instalaciones para gráficos
npm install @angular/cdk --save
npm install @swimlane/ngx-charts --save

// Firebase instalacion
npm install -g firebase-tools

firebase init

firebase deploy
```