### Para crear un archivo .exe del proyecto:    
[Crear .exe para windows con electron](https://stackoverflow.com/questions/31286924/how-to-deploy-an-electron-app-as-a-executable-or-installable-in-windows)

### Bloque if else:
```
<div *ngIf="mascota; else sinMascota">
</div>
<ng-template #sinMascota>
```

### Declarar arrays:
[Arrays en typescript](https://stackoverflow.com/questions/38875051/declare-an-array-in-typescript)

### Abrir carpeta de archivos para seleccionar:
```
import { remote } from 'electron';

remote.dialog.showOpenDialog({title: 'Select a folder', properties: ['openDirectory']}, (folderPath) => {
  if (folderPath === undefined){
    console.log("You didn't select a folder");
    return;`
  }
});
```