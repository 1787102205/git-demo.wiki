Welcome to the git-demo wiki!
# 首次尝试Wiki
```
class Main{
public static void main(string[] args){

  }
}
```



```java
class Solution {
    // public int[] getLeastNumbers(int[] arr, int k) {
        //方法一：原生排序
        // Arrays.sort(arr);
        // int[] vect =new int[k];
        // for(int i=0;i<k;i++){
        //     vect[i]=arr[i];
        // }
        // return vect;

        //方法二：选择排序只排前k个,时间复杂度为O(n*k)
    //    for(int i=0;i<k;i++){
    //        int temp = i;
    //        for(int j=i+1;j<arr.length;j++){
    //         if(arr[j]<arr[temp])
    //         temp = j;
    //        }
    //        int t=arr[i];
    //        arr[i]=arr[temp];
    //        arr[temp]=t;
    //    }
    //     int[] vect =new int[k];
    //     for(int i=0;i<k;i++){
    //         vect[i]=arr[i];
    //     }
    //     return vect;
    // //方法三：快速排序（只排半边）：是最有效的方法,时间复杂度为O(n)
    //  public int[] getLeastNumbers(int[] arr, int k) {
    //      if(arr.length==0||k==0)return new int[0];
    //      quickSort(arr,0,arr.length-1,k);
    //      return Arrays.copyOf(arr,k);
    // }
    // void quickSort(int[] arr,int start,int end,int k){
    //    if(start<end){//此处不加这个if条件会报错
    //     int index = getIndex(arr,start,end);
    //      if(index==k)return;
    //       if(index<k)quickSort(arr,index+1,end,k);
    //       else quickSort(arr,start,index-1,k);
    //     }
    // }
    // int getIndex(int[] arr,int start,int end){
    //     int temp = arr[start];
    //     int low = start;
    //     int high = end;
    //     while(low<high){
    //         while(arr[high]>=temp&&high>low)high--;
    //         arr[low]=arr[high];
    //         while(arr[low]<=temp&&low<high)low++;
    //         arr[high]=arr[low];
    //     }    
    //     arr[low]=temp;
    //     return low;
    // //     }
    // // 方法四：维持一个大顶堆，时间复杂度为O(NlogK),java默认为小顶堆，需要重写比较器
    // public int[] getLeastNumbers(int[] arr, int k) {
    //     if(arr.length==0||k==0)return new int[0];
    //     Queue<Integer> pq = new PriorityQueue<>((v1,v2)->v2-v1);
    //     for(int i =0;i<arr.length;i++){
    //         if(pq.size()<k){
    //             pq.offer(arr[i]);
    //          }else if(pq.peek()>arr[i]){
    //             pq.poll();
    //             pq.offer(arr[i]);
    //         }
    //     }
    //     int[]  res = new int[k];
    //     int j=0;
    //     for(int num:pq){
    //         res[j++]=num;
    //     }
    //     return res;

    // }
}
```