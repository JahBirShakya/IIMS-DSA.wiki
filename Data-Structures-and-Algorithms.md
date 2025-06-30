# Merge Sort

void merge(int arr[],int st,int mid,int end){
    int temp[end-st+1];//temporary array to store the merged result
    int i=st,j=mid+1,idx=0;
    
    //merge two halves of the array into temp
    while(i<=mid && j<=end){
        if(arr[i]<=arr[j]){
            temp[idx]=arr[i];
            i++;
   }else{
            temp[idx]=arr[j];
            j++;
        }
        idx++;
        }
        
        //copy the remaining element of the left half
        while(i<=mid){
            temp[idx]=arr[i];
            i++; 
            idx++;
        }
        
        //copy the remaining element of the right half
        while(j<=end){
            temp[idx]=arr[j];
            j++;
            idx++;
        }
        //copy the sorted elements back into the original array
        for(int i=0;i<(end-st+1);i++){
            arr[st +i]=temp[i];
            
        }
}

void mergeSort(int arr[],int st,int end){
    if(st<end){
    int mid=st+(end-st)/2;//find the middle point
    mergeSort(arr,st,mid);//sort the left half
    mergeSort(arr,mid+1,end);//sort the right half
    merge(arr,st,mid,end);//merge the sorted halves
        }
}
