package matrix;
import java.util.Scanner;

public class MatriX {

    
    public static void main(String[] args) {
        int n, i, j, k;
        
        System.out.println("Inserir n: ");
        Scanner leitor = new Scanner(System.in);
        n = leitor.nextInt();
        
        int [][] matrix = new int [n][n];
        
               
        for(i=0; i<=0; i++){
            for(j=0; j<matrix[i].length; j++){
                
            matrix[i][j] = 1;
            
            
           // System.out.print(matrix[i][j] + " ");
            }           
            }
        
        /*
        for(i=1; i<matrix.length; i++){
            for(j=1; j<matrix[i].length; j++ ){
                for(k=i; k<matrix[].length; k++){
        
            matrix[i][j] = matrix[i][j] + matrix[k][j-1];
            
            //System.out.print(matrix[i][j] + " ");
            }
            }                    
        }
        
        for(i=1; i<matrix.length; i++){
            for(j=1; j>matrix[i].length; j++){
                
                matrix[i][j] = matrix[i-1][j];
                
               // System.out.print(matrix[i][j] + " ");
                
            }
        }
        
        for(i=1; i<matrix.length; i++){
            for(j=i; j<matrix[i].length; j++){
            
                matrix[i][j] = matrix[i][j-1] + matrix[i-1][j] - matrix[i-1][j-1];
                
                //System.out.print(matrix[i][j] + " ");
                
            }
        
        }
        */
        for(i=0; i<matrix.length; i++ ){
        
            for(j=0; j<matrix[i].length; j++){
            
                System.out.print(matrix[i][j] + " ");
                
            }
                System.out.println("");
        } 
        
    }
    
}