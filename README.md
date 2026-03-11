# 02_verificador_senha_c_estruturadedados
#include <stdio.h>
#include <string.h>

// variaveis

int main () {
    char senha_correta [10] = "senha123"; // Senha fixa armazenada
    char tentativa[10];                   // Onde a entrada do usuário vai
    int tentativas = 0;                   // Contador de erros

    // entradas  

    while (tentativas < 3) { 
      printf(" Digite a senha: "); 
      scanf("%s", &tentativa);

    //saídas 

    if (strcmp (senha_correta, tentativa) == 0)  {  // strcmp é uma função de comparação de strings (texto).
        return 0;
    } else { 
        tentativas++; 
        printf("Senha incorreta! Tentativas restantes: %d\n", 3 - tentativas); 
    }
    
    }

        printf ("Sistema bloqueado devido ao excesso de erros\n"); 

    
    return 0 ;
}
