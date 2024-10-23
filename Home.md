Nosso sistema será um controle de frigorífico, onde será possível cadastrar os animais (Frango, Bovino, Suíno), assim como seus diversos atributos, e relacioná-los a lotes.
Classes:

id + tipo

1 frango
2 boi


Classe arranjo Lote: - 
Atributos:
	id (Identificador unico do lote)
	descricao (deixa o usuario escrever)
	tipo -> Bovino
	lista -> typeof() == Bovino
	
	
Metodo:
	Criar Lote
	

Classe Abstrata Animal:

Atributos:

    id (Identificador único de cada animal) int
    peso (Peso do animal em kg) double
    idade (Idade do animal em dias) int
    dataDeChegada (Data de chegada do animal) (Data de cadastro NOW()) data-string decidir

Métodos:

    Getters e Setters para todos os atributos.
    public int getId(): Retorna o ID do animal.
    public double getPeso(): Retorna o peso do animal.
    public void setPeso(double peso): Define o peso do animal.
    public int getIdade(): Retorna a idade do animal em dias.
    public void setIdade(int idade): Define a idade do animal.
    public String getDataDeChegada(): Retorna a data prevista para o abate.
    public void setDataDeChegada(String dataDoAbate): Define a data do abate.

Classe Frango que estende Animal:

Atributos:

    tipoDeFrango (Específico para abate ou poedeiro, que coloca ovos)

Métodos:

    Getters e Setters para todos os atributos.
    public String getTipoDeFrango(): Retorna o tipo de frango (abate ou poedeiro).
    public void setTipoDeFrango(String tipoDeFrango): Define o tipo de frango.
    
Classe Bovino que estende Animal:

Atributos:

    raca (Raça do boi)
    percentualMusculo (Percentual de músculo do bovino)
    percentualGordura (Percentual de gordura do bovino)

Métodos:

    Getters e Setters para todos os atributos.
    public String getRaca(): Retorna a raça do bovino.
    public void setRaca(String raca): Define a raça do bovino.
    public double getPercentualMusculo(): Retorna o percentual de músculo.
    public void setPercentualMusculo(double percentualMusculo): Define o percentual de músculo.
    public double getPercentualGordura(): Retorna o percentual de gordura.
    public void setPercentualGordura(double percentualGordura): Define o percentual de gordura.

Classe Suíno que estende Animal:

Atributos:

    percentualCarneMagra (Percentual de carne magra do suíno)

Métodos:

    Getters e Setters para o atributo.
    public double getPercentualCarneMagra(): Retorna o percentual de carne magra.
    public void setPercentualCarneMagra(double percentualCarneMagra): Define o percentual de carne magra.

