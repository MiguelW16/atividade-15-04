

Codigo corrigido:
# atividade-15-04
package org.senai.exemplos;


public abstract class Funcionario {
    protected String nome;
    protected double salario;
    protected double percentual = 0.10;

    public Funcionario(String nome, double salario) {
        this.nome = nome;
        this.salario = salario;
    }

    public double calcularBonus() {
        return salario + (salario * percentual);
    }

    public void mostrarDados(){
        System.out.println("Nome: " + nome + " | Salário: " + salario);
    }

}

package org.senai.exemplos;

public class Gerente extends Funcionario {
    private double bonusExtra;

    public Gerente(String nome, double salario, double bonusExtra){
        super(nome, salario);
        this.bonusExtra = bonusExtra;
    }

    @Override
    public double calcularBonus() {
        double total = salario + (salario * percentual) + bonusExtra;
        System.out.println("Seu salario mais bônus: " + total);;
        return total;
    }

    public void mostrarBonus(){
        System.out.println("Bônus extra: "  + bonusExtra);
    }
}

package org.senai.exemplos;


public class Main {
    public static void main(String[] args) {

        Gerente geren1 = new Gerente("Keyla", 4000.00, 500.00);
        geren1.mostrarDados();
        geren1.mostrarBonus();
        geren1.calcularBonus();

    }
}
