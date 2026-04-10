# PROJETO-ENIGMA
# *Documentação “O Decifrador*

Alunos: 
-Mariana Archanjo
 -Maria Vitória
-Miguel Acosta 
 -Arthur Sousa

Funções:
-Mariana: Documentação, Pesquisa e Planejamento
- Maria Vitória:  : Escrita do código e descriptografia e Decisão/Pares QA
-Miguel: Fluxograma 
-Arthur: Gerência da Configuração

Pesquisa:Software fará:
-Decifrar mensagens utilizando a Cifra de César (deslocamento de caracteres).
-Decodificar strings em Base64.

Pesquisa Técnica: “O Decifrador”
Cifra de César: técnica de substituição onde cada letra do texto é substituída por outra, que se encontra um número fixo de posição adiante.

  # *Planejamento de Projeto:*

# Arquivo do Código:
[código.c](https://github.com/user-attachments/files/26638014/codigo.c)

#include <stdio.h>
#include <string.h>
#include <ctype.h>

    // Funcao para descriptografar
    void descriptografar(char texto[], int chave) {
    for (int i = 0; texto[i] != '\0'; i++) {

    if (isalpha(texto[i])) {
    char base;

    if (islower(texto[i]))
    base = 'a';
    else
    base = 'A';

    texto[i] = (texto[i] - base - chave + 26) % 26 + base;
    }
    }
    }

    // Funcao simples para ver se parece correto
    int verificar(char texto[]) {
    int pontos = 0;

    if (strstr(texto, "a")) pontos++;
    if (strstr(texto, "e")) pontos++;
    if (strstr(texto, "o")) pontos++;
    if (strstr(texto, "the")) pontos += 2;
    if (strstr(texto, "de")) pontos += 2;

    return pontos;
    }

    // Funcao principal de descoberta
    void descobrir(char texto[]) {
    char copia[200];
    char melhor[200];
    int melhor_pontos = -1;
    int melhor_chave = 0;

    for (int chave = 1; chave <= 25; chave++) {

    strcpy(copia, texto);

    descriptografar(copia, chave);

    int pontos = verificar(copia);

    printf("Chave %d: %s", chave, copia);

    if (pontos > melhor_pontos) {
    melhor_pontos = pontos;
    melhor_chave = chave;
    strcpy(melhor, copia);
    }
    }

    printf("\n=== MELHOR RESULTADO ===\n");
    printf("Chave: %d\n", melhor_chave);
    printf("Mensagem: %s\n", melhor);
    }

    int main() {
    char mensagem[200];

    printf("Digite a mensagem cifrada: ");
    fgets(mensagem, sizeof(mensagem), stdin);

    descobrir(mensagem);

    return 0;
    }



# *Fluxograma:*




<img width="641" height="966" alt="image" src="https://github.com/user-attachments/assets/846d1ce5-611c-40ba-9985-387c61417485" />


# Kamban

[tabela planejamento.pdf](https://github.com/user-attachments/files/26638082/tabela.planejamento.pdf)
<img width="1920" height="1080" alt="Kanban" src="https://github.com/user-attachments/assets/8daa3ffa-7259-4608-96d1-b46534826220" />


