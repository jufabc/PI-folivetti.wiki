package shuffle;
import java.util.Scanner;
import java.util.Random;

public class Shuffle {


    public static void main(String[] args) {
        
        int i, j, n;
        double a;
        
        System.out.println("Insira o número de termos: ");
        Scanner leitor = new Scanner(System.in); 
		
	n = leitor.nextInt();
                
        System.out.println("Insira os termos: ");
        Scanner leitor2 = new Scanner(System.in);        
                
	Random rnd = new Random(n);
                
        j = rnd.nextInt(n); //uma variável qualquer para representar o valor aleatório 
                
	double [] x = new double[n];
                    
	    for(i=0; i<n; i++){
                    
			x[i] = leitor2.nextDouble();
                                                          
                }
                
            for(i=0; i<n; i++){
                    a = x[i];
                    x[i] = x[j];
                    x[j] = a; //(?????) acho q é pq tenho q atualizar as duas variáveis, se fizesse só a 1ª igualdade, atualizaria só a varalvel x[i] 
                                // mas, neste caso, o x[j] valerá x[j] pois o valor de x[i] foi atualizado para x[j]
                    System.out.println(x[i]); 
                    
                }   
                
            //for(i=0; i<n; i++){
                
                   //System.out.println(x[j]);
                
               //}
    }
    
}
