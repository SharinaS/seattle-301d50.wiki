## Examples from Class

### Goal: get all the people to shake everyone else’s hand
    let people = ['Julie', 'Sharina', 'John', 'Sarah', 'James'];
    
    for(let i = 0; i<people.length; i++){
      for(let x = 0; x < people.length; x++){
        if(i !== x){
          // console.log(`${people[i]} is shaking ${people[x]}'s hand`);
        }
      }
    }



### CHALLENGE: which array has the lowest sum?
    let a = [
      [2,4,6,8],
      [1,3,7,9],
      [4,3,8,6],
    ];
      let smallest = {i:-1, sum: 10000};

    for(let i = 0; i < a.length; i++){
      let counter = 0;
      console.log('smallest', smallest);
      for(let x = 0; x < a[i].length; x++){
        counter += a[i][x];
        console.log(counter)
      }
      if(counter <= smallest.sum){
        console.log('in the if');
        smallest.sum = counter;
        smallest.i = i;
      }
    console.log(smallest.i);
    }
