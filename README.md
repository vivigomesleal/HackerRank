# HackerRank
Atividade do Challenge Solved

## 1- A Very Big Sum

function aVeryBigSum(ar) {
    return ar.reduce((acc, num) => acc + num, 0);
}

## 2- Compare the Triplets

   function compareTriplets(a, b) {
    let alice = 0;
    let bob = 0;

    for (let i = 0; i < 3; i++) {
        if (a[i] > b[i]) {
            alice++;
        } else if (a[i] < b[i]) {
            bob++;
        }
    }

    return [alice, bob];
}

## 3-  Plus Minus

function plusMinus(arr) {
    const n = arr.length;  

    let positives = 0;
    let negatives = 0;
    let zeros = 0;

    
    for (let num of arr) {
        if (num > 0) positives++;
        else if (num < 0) negatives++;
        else zeros++;
    }

}

## 4- Simple Array Sum

function simpleArraySum(ar) {
    return ar.reduce((acc, num) => acc + num, 0);
}

## 5- Solve Me fIRST

function solveMeFirst(a, b) {
    return a + b;   
 }



