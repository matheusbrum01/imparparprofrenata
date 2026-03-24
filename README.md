1- Impar ou Par
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.print("Digite um número inteiro: ");
        int numero = leia.nextInt();

        if (numero % 2 == 0) {
            System.out.println("PAR");
        } else {
            System.out.println("ÍMPAR");
        }

    }
}
2- Maior ou igual
public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.print("Digite o primeiro número: ");
        int n1 = leia.nextInt();

        System.out.print("Digite o segundo número: ");
        int n2 = leia.nextInt();

        if (n1 > n2) {
            System.out.println("Maior: " + n1);
        } else if (n2 > n1) {
            System.out.println("Maior: " + n2);
        } else {
            System.out.println("Iguais");
        }

    }
3- Calculadora com Menu
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.println("=== CALCULADORA ===");
        System.out.println("1 - Somar");
        System.out.println("2 - Subtrair");
        System.out.println("3 - Multiplicar");
        System.out.println("4 - Dividir");
        System.out.print("Escolha uma opção: ");
        int opcao = leia.nextInt();

        System.out.print("Digite o primeiro número: ");
        double n1 = leia.nextDouble();

        System.out.print("Digite o segundo número: ");
        double n2 = leia.nextDouble();

        switch (opcao) {
            case 1:
                System.out.println("Resultado: " + (n1 + n2));
                break;
            case 2:
                System.out.println("Resultado: " + (n1 - n2));
                break;
            case 3:
                System.out.println("Resultado: " + (n1 * n2));
                break;
            case 4:
                if (n2 == 0) {
                    System.out.println("Erro: divisão por zero não é permitida!");
                } else {
                    System.out.println("Resultado: " + (n1 / n2));
                }
                break;
            default:
                System.out.println("Opção inválida!");
        }
        
    }
}
4- Nota entre 0 e 100
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        double nota;

        do {
            System.out.print("Digite uma nota entre 0 e 100: ");
            nota = leia.nextDouble();

            if (nota < 0 || nota > 100) {
                System.out.println("Valor inválido! Tente novamente.");
            }

        } while (nota < 0 || nota > 100);

        System.out.println("Nota válida: " + nota);

    }
}
5- Sentinela (parada no 0)
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        int numero;
        int maior = 0, menor = 0;
        boolean primeiro = true;

        System.out.println("Digite números (0 para parar):");

        while (true) {
            numero = leia.nextInt();

            if (numero == 0) {
                break;
            }

            if (primeiro) {
                maior = numero;
                menor = numero;
                primeiro = false;
            } else {
                if (numero > maior) {
                    maior = numero;
                }
                if (numero < menor) {
                    menor = numero;
                }
            }
        }

        if (primeiro) {
            System.out.println("Nenhum número válido foi digitado.");
        } else {
            System.out.println("Maior: " + maior);
            System.out.println("Menor: " + menor);
        }

    }
}
6- Simulador de caixa
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        double saldo = 1000.0;
        int opcao;

        do {
            System.out.println("\n=== MENU ===");
            System.out.println("1 - Depositar");
            System.out.println("2 - Sacar");
            System.out.println("3 - Ver saldo");
            System.out.println("4 - Sair");
            System.out.print("Escolha uma opção: ");
            opcao = leia.nextInt();

            switch (opcao) {
                case 1:
                    System.out.print("Valor para depósito: ");
                    double deposito = leia.nextDouble();
                    if (deposito > 0) {
                        saldo += deposito;
                        System.out.println("Depósito realizado!");
                    } else {
                        System.out.println("Valor inválido!");
                    }
                    break;

                case 2:
                    System.out.print("Valor para saque: ");
                    double saque = leia.nextDouble();
                    if (saque > 0 && saque <= saldo) {
                        saldo -= saque;
                        System.out.println("Saque realizado!");
                    } else {
                        System.out.println("Saque inválido!");
                    }
                    break;

                case 3:
                    System.out.println("Saldo atual: R$ " + saldo);
                    break;

                case 4:
                    System.out.println("Saindo...");
                    break;

                default:
                    System.out.println("Opção inválida!");
            }

        } while (opcao != 4);

        System.out.println("Saldo final: R$ " + saldo);

    }
}
7- Desconto por categoria
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.print("Digite o valor da compra: ");
        double valor = leia.nextDouble();

        System.out.print("Digite a categoria (1=comum, 2=premium, 3=funcionário): ");
        int categoria = leia.nextInt();

        double desconto = 0;

        switch (categoria) {
            case 1:
                desconto = valor * 0.05;
                break;
            case 2:
                desconto = valor * 0.10;
                break;
            case 3:
                desconto = valor * 0.15;
                break;
            default:
                System.out.println("Categoria inválida!");
                leia.close();
                return;
        }

        double valorFinal = valor - desconto;

        System.out.println("Valor do desconto: R$ " + desconto);
        System.out.println("Valor final a pagar: R$ " + valorFinal);

    }
}
8- Contagem de valores
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        int positivos = 0, negativos = 0, zeros = 0;

        for (int i = 1; i <= 10; i++) {
            System.out.print("Digite o " + i + "º número: ");
            int numero = leia.nextInt();

            if (numero > 0) {
                positivos++;
            } else if (numero < 0) {
                negativos++;
            } else {
                zeros++;
            }
        }

        System.out.println("\nTotal de positivos: " + positivos);
        System.out.println("Total de negativos: " + negativos);
        System.out.println("Total de zeros: " + zeros);

    }
}
9- Soma de 1 até N
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.print("Digite um número inteiro N: ");
        int N = leia.nextInt();

        int soma = 0;

        for (int i = 1; i <= N; i++) {
            soma += i;  // soma = soma + i
        }

        System.out.println("A soma de 1 até " + N + " é: " + soma);
    }
}
10- Contagem regressiva e soma 
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner leia = new Scanner(System.in);

        System.out.print("Digite um número inteiro N (N > 0): ");
        int N = leia.nextInt();

        if (N <= 0) {
            System.out.println("Número inválido! Deve ser maior que 0.");
            leia.close();
            return;
        }

        int soma = 0;

        System.out.print("Contagem regressiva: ");
        for (int i = N; i >= 1; i--) {
            System.out.print(i + " ");
            soma += i;
        }

        System.out.println("\nSoma = " + soma);

    }
}
