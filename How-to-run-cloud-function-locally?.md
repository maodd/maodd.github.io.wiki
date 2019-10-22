```
import { AngularFireFunctions } from '@angular/fire/functions'

export mainComponent {
  constructor(private firefunctions: AngularFireFunctions) { 
    if (environment.myApp.useLocalFunctions) {
      this.firefunctions.functions.useFunctionsEmulator('http://localhost:5000')   
    }
  }
}
```