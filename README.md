# teste_classe_POO
class Pirilampo: # vaga-lume
    def __init__(self, nome, cor):
        self.nome = nome
        self.idade = 0 
        self.tamanho = 0
        self.cor = cor
        self.brilho = 0

# Alteração da cor do pirilampo
    def alterar_cor(self, cor):
        if self.cor == cor:
            print(f"A cor {cor} já é a minha cor.")
            return
        
        if cor != "amarelo" and cor != "verde" and cor != "vermelho":
            print(f"A cor {cor} não é permitida.")
            return
    
        print(f"Antes o pirilampo {self.nome} tinha a cor {self.cor} e agora tenho a cor {cor}.")    
        self.cor = cor

# Alteração da intensidade do brilho do pirilampo
    def alterar_intensidade(self, brilho):
        if brilho < 0 or brilho > 100:
            print("Não posso alterar a intensidade do brilho.")
            return
        
        print(f"Sou da cor {self.cor} e a intensidade do meu brilho é {brilho} %.")
        self.brilho = brilho

# Main
pirilampo_1 = Pirilampo("Luciferino", "verde")
pirilampo_2 = Pirilampo("Vivido", "amarelo")

pirilampo_1.alterar_cor("roxo")
pirilampo_1.alterar_cor("verde")
pirilampo_1.alterar_cor("rosa")

pirilampo_2.alterar_cor("preto")
pirilampo_2.alterar_intensidade(50)
