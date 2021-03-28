## Sample Code 1

calculate.js

`export default function(scores) { return x; }`

main.vue

```
import calculate from '../assets/js/calculate.js'

caculate(scoreArray)
```

## Sample Code 2

calculate.js
```
export default class  {
    static totalScore(scores) {
        scores.forEach(score => total = total + rule.score)
        return total;
    }
}
```

main.vue
```
import calculate from '../assets/js/calculate.js'

caculate.totalScore(scoreArray)
```

## Sample Code 3
calculate.js
```
export class cal {
    static totalScore(rules) {
        let total = 0
        rules.forEach(rule => total = total + rule.modelKey)
        return total;
    }
}
```

main.vue
```
import { cal } from '../assets/js/calculate.js'

cal.totalScore(scoreArray)
```