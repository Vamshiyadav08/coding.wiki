let string = "vamshi yeadav";
string = string.toLowerCase();
let count = {};
for(let i of string){
   //
    if(count[i]){
        count[i]= count[i]+1;
    }else{
        count[i]=1
    }
}

So the above program is count of each charecter in a string
