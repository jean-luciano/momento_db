1.1 Inclua suas próprias informações no departamento de Tecnologia da empresa.



Comando usado:

db.funcionarios.insertOne({

&#x20; \_id: 999,

&#x20; primeiro\_nome: "Thales",

&#x20; sobrenome: "Carvalho",

&#x20; email: "thalescarvalho@momento.com",

&#x20; telefone: "11940028922",

&#x20; data\_contratacao: ISODate("2026-11-15T15:51:00.000Z"),

&#x20; cargo\_id: 9,

&#x20; salario: NumberDecimal("5000.00"),

&#x20; gerente\_id: 100,

&#x20; departamento\_id: 6,

&#x20; dependentes: \[]

});





&#x20;1.2 Agora que você faz parte da equipe, quantos funcionários temos ao total na empresa?



R: 50

Comando usado: db.funcionarios.countDocuments()





1.3 Quantos funcionários trabalham especificamente no Departamento de Tecnologia?



R: 9

Comando usado: db.funcionarios.countDocuments({ departamento\_id: 6 })





1.4 Liste todos os departamentos que existem na empresa. Quantos são?



R:Administração, Marketing, Suprimentos, Recursos Humanos, Transportes, Tecnologia, Relações Públicas, Vendas, Executivo, Finanças, Contabilidade, Biotecnologia, Tecnologias Avançadas. 13

Comando usado: 

db.departamentos.find({}, { \_id: 1, nome: 1 })



1.5 Quantos escritórios a Momento possui? Em quais países?



R: 9. EUA, Canadá, Reino Unido, Alemanha e Wakanda

Comando usado:

db.escritorios.countDocuments()

db.escritorios.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "paises",

&#x20;     localField: "pais\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "pais\_info"

&#x20;   }

&#x20; },

&#x20; { 

&#x20;   $unwind: "$pais\_info" 

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     escritorio: "$nome",

&#x20;     pais: "$pais\_info.nome"

&#x20;   }

&#x20; }

])







Nível 2: Análise Financeira Básica

2.1 Quantos funcionários trabalham no Departamento de Vendas?



R: 5

Comando usado:

db.departamentos.aggregate(\[

&#x20; { $match: { nome: "Vendas" } },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "departamento\_id",

&#x20;     as: "funcionarios\_vendas"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     departamento: "$nome",

&#x20;     total\_funcionarios: { $size: "$funcionarios\_vendas" }

&#x20;   }

&#x20; }

])



2.2 Qual é o custo total com salários do Departamento de Vendas?



R: R$51.500,00

Comando usado:

db.departamentos.aggregate(\[

&#x20; { $match: { nome: "Vendas" } },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "departamento\_id",

&#x20;     as: "funcionarios\_vendas"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$funcionarios\_vendas" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$nome",

&#x20;     custo\_total\_salarios: { $sum: "$funcionarios\_vendas.salario" },

&#x20;     total\_funcionarios: { $sum: 1 }

&#x20;   }

&#x20; }

])



2.3 Qual é a média salarial da empresa, excluindo os cargos de CEO, CMO e CFO?



R: R$ 9.262,34

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "cargos",

&#x20;     localField: "cargo\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "cargo\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$cargo\_info" },

&#x20; {

&#x20;   $match: {

&#x20;     "cargo\_info.nome": { $nin: \["CEO", "CMO", "CFO"] }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: null,

&#x20;     media\_salarial: { $avg: "$salario" },

&#x20;     total\_funcionarios\_considerados: { $sum: 1 }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     media\_salarial: { $round: \["$media\_salarial", 2] },

&#x20;     total\_funcionarios\_considerados: 1

&#x20;   }

&#x20; }

])



2.4 Qual é a média salarial do Departamento de Tecnologia?



R:R$ 6.588,89

Comando usado:

db.departamentos.aggregate(\[

&#x20; { $match: { nome: "Tecnologia" } },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "departamento\_id",

&#x20;     as: "funcionarios\_tech"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$funcionarios\_tech" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$nome",

&#x20;     media\_salarial: { $avg: "$funcionarios\_tech.salario" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     departamento: "$\_id",

&#x20;     media\_salarial: { $round: \["$media\_salarial", 2] }

&#x20;   }

&#x20; }

])





2.5 Qual departamento possui a maior média salarial?



R: Tecnologias Avançadas com uma média de R$21.657,50

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$departamento\_id",

&#x20;     media\_salarial: { $avg: "$salario" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "departamentos",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "dept\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$dept\_info" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     departamento: "$dept\_info.nome",

&#x20;     media\_salarial: { $round: \["$media\_salarial", 2] }

&#x20;   }

&#x20; },

&#x20; { $sort: { media\_salarial: -1 } },

&#x20; { $limit: 1 }

])



2.6 Qual departamento possui o menor número de funcionários?



R: Administração com apenas 1 funcionário

Comando usado:

db.departamentos.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "departamento\_id",

&#x20;     as: "funcionarios"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     departamento: "$nome",

&#x20;     total\_funcionarios: { $size: "$funcionarios" }

&#x20;   }

&#x20; },

&#x20; { $sort: { total\_funcionarios: 1 } },

&#x20; { $limit: 1 }

])



Nível 3: Recursos Humanos

3.1 Quantos funcionários da empresa Momento possuem cônjuges?



R: 4

Comando usado:

db.funcionarios.countDocuments({

&#x20; "dependentes.relacionamento": "Cônjuge"

})



3.2 Quantos funcionários possuem filhos registrados?



R: 30

Comando usado:

db.funcionarios.countDocuments({

&#x20; "dependentes.relacionamento": { $in: \["Filha(o)"] }

})



3.3 Qual funcionário foi contratado há mais tempo na empresa?



R: Madeleine Prior

Comando usado:

db.funcionarios.find(

&#x20; {},

&#x20; { \_id: 0, primeiro\_nome: 1, sobrenome: 1, data\_contratacao: 1 }

).sort({ data\_contratacao: 1 }).limit(1)



3.4 Qual funcionário foi contratado há menos tempo na empresa?



R: Eu mesmo

Comando usado:

db.funcionarios.find(

&#x20; {},

&#x20; { \_id: 0, primeiro\_nome: 1, sobrenome: 1, data\_contratacao: 1 }

).sort({ data\_contratacao: -1 }).limit(1)



3.5 Liste os 5 funcionários com mais tempo de casa, ordenados pela data de contratação.



R:Madeleine Prior, Jennifer Whalen, Neena Kochhar, Alexander Hunold e Bruce Ernst

Comando usado:

db.funcionarios.find(

&#x20; {},

&#x20; { \_id: 0, primeiro\_nome: 1, sobrenome: 1, data\_contratacao: 1 }

).sort({ data\_contratacao: 1 }).limit(5)



3.6 Quantos funcionários foram contratados na década de 1990 (entre 1990-1999)?



R: 37

Comando usado:

db.funcionarios.countDocuments({

&#x20; data\_contratacao: {

&#x20;   $gte: ISODate("1990-01-01T00:00:00.000Z"),

&#x20;   $lt: ISODate("2000-01-01T00:00:00.000Z")

&#x20; }

})



3.7 Como a média salarial da Momento evoluiu ao longo dos anos? Agrupe por ano de contratação e calcule a média salarial.



R: 1987 = 14.200

1989 = 17.000

1990 = 9.000

1991 = 6.000

1993 = 17.000

1994 = 12.847,50

1995 = 5.500

1996 = 6.450

1998 = 5.816,67

1999 = 5.150

2024 = 13.687,50

2026 = 5.000

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: { $year: "$data\_contratacao" },

&#x20;     media\_salarial: { $avg: "$salario" },

&#x20;     total\_contratados: { $sum: 1 }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     ano\_contratacao: "$\_id",

&#x20;     media\_salarial: { $round: \["$media\_salarial", 2] },

&#x20;     total\_contratados: 1

&#x20;   }

&#x20; },

&#x20; { $sort: { ano\_contratacao: 1 } }

])





Nível 4: Operações e Escritórios

4.1 Qual é o custo total de suprimentos em cada escritório? Ordene do mais caro ao mais barato.



R: Umprella Corp = 405.000

Baxter Building = 403.752,85

Wayne Offices = 148.000

Shuri's Palace = 5.505,70

Sala Winter = 5.050,07

House of Mystery escritórios = 4.000

Arkham Base = 2.000

Comando usado:

db.escritorios.aggregate(\[

&#x20; { $unwind: "$suprimentos" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$nome",

&#x20;     custo: { $sum: "$suprimentos.custo" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     escritorio: "$\_id",

&#x20;     custo: 1

&#x20;   }

&#x20; },

&#x20; { $sort: { custo: -1 } }

])



4.2 Qual escritório possui a maior quantidade de diferentes tipos de suprimentos?



R: Shuri's Palace com 4 tipos

Comando usado:

db.escritorios.aggregate(\[

&#x20; { $unwind: "$suprimentos" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$nome",

&#x20;     tipos\_unicos: { $addToSet: "$suprimentos.nome" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     escritorio: "$\_id",

&#x20;     qtd\_tipos\_suprimentos: { $size: "$tipos\_unicos" }

&#x20;   }

&#x20; },

&#x20; { $sort: { qtd\_tipos\_suprimentos: -1 } },

&#x20; { $limit: 1 }

])



4.3 Qual é o suprimento mais caro (considerando preço unitário) em toda a empresa?



R:Umbrella Corp com 15 Computers, preço unitário é R$13.333,33

Comando usado:

db.escritorios.aggregate(\[

&#x20; { $unwind: "$suprimentos" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     escritorio: "$nome",

&#x20;     suprimento: "$suprimentos.nome",

&#x20;     quantidade: "$suprimentos.quantidade",

&#x20;     custo\_linha: "$suprimentos.custo",

&#x20;     preco\_unitario: {

&#x20;       $round: \[

&#x20;         { $divide: \["$suprimentos.custo", "$suprimentos.quantidade"] },

&#x20;         2

&#x20;       ]

&#x20;     }

&#x20;   }

&#x20; },

&#x20; { $sort: { preco\_unitario: -1 } },

&#x20; { $limit: 1 }

])



4.4 Calcule o valor total do inventário de suprimentos da empresa (quantidade × preço unitário de todos os itens em todos os escritórios).



R: 973.308,62

Comando usado:

db.escritorios.aggregate(\[

&#x20; { $unwind: "$suprimentos" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: null,

&#x20;     valor\_total\_inventario: { $sum: "$suprimentos.custo" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     valor\_total\_inventario: 1

&#x20;   }

&#x20; }

])



Nível 5: Produtos e Vendas

5.1 Quais produtos foram vendidos pela Momento? Liste todos os produtos únicos.



R:Fake Batarang, Sabre de Luz (Mace Windu), Nulificador Total, Lança-Teias, Laço da Verdade, Uniforme do Superman, Sentinelas do Bolívar Trask, Capacete do Homem-Formiga, Laço da Honestidade, Batarangs Oficiais, Uniforme de Moléculas Instáveis

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "produto\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$produto\_info.nome"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     produto: "$\_id"

&#x20;   }

&#x20; }

])



5.2 Qual é o produto mais vendido (maior quantidade total)?



R: Uniforme do Superman com 177 vendas

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$produto\_id",

&#x20;     quantidade\_total: { $sum: "$quantidade" }

&#x20;   }

&#x20; },

&#x20; { $sort: { quantidade\_total: -1 } },

&#x20; { $limit: 1 },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     produto: "$produto\_info.nome",

&#x20;     quantidade\_total: 1

&#x20;   }

&#x20; }

])



5.3 Qual é o produto menos vendido?



R: Batarangs Oficiais com apenas 3 vendidos

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$produto\_id",

&#x20;     quantidade\_total: { $sum: "$quantidade" }

&#x20;   }

&#x20; },

&#x20; { $sort: { quantidade\_total: 1 } },

&#x20; { $limit: 1 },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     produto: "$produto\_info.nome",

&#x20;     quantidade\_total: 1

&#x20;   }

&#x20; }

])



5.4 Pensando na relação quantidade × valor unitário, qual produto gerou mais receita para a empresa?



R:Uniforme do Superman com receita total de R$53.123,01

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "produto\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$produto\_info.nome",

&#x20;     receita\_total: {

&#x20;       $sum: { $multiply: \["$quantidade", "$produto\_info.preco\_unitario"] }

&#x20;     }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     produto: "$\_id",

&#x20;     receita\_total: { $round: \["$receita\_total", 2] }

&#x20;   }

&#x20; },

&#x20; { $sort: { receita\_total: -1 } },

&#x20; { $limit: 1 }

])



5.5 Qual é o produto mais caro (maior preço unitário) no catálogo?



R: Sabre de Luz (Mace Windu) custando R$990,29

Comando usado:

db.produtos.find(

&#x20; {},

&#x20; { \_id: 0, nome: 1, preco\_unitario: 1 }

).sort({ preco\_unitario: -1 }).limit(1)



5.6 Qual foi o faturamento total da empresa em vendas?



R: R$159.186,48

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "produto\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: null,

&#x20;     faturamento\_total: {

&#x20;       $sum: { $multiply: \["$quantidade", "$produto\_info.preco\_unitario"] }

&#x20;     }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     faturamento\_total: { $round: \["$faturamento\_total", 2] }

&#x20;   }

&#x20; }

])



5.7 Quantas vendas foram realizadas no mês de junho de 2023?



R: 9 vendas

Comando usado:

db.vendas.countDocuments({

&#x20; data\_venda: {

&#x20;   $gte: ISODate("2023-06-01T00:00:00.000Z"),

&#x20;   $lt: ISODate("2023-07-01T00:00:00.000Z")

&#x20; }

})



5.8 Qual vendedor realizou mais vendas (em quantidade de transações)?



R: Jonathon Taylor com 4 vendas

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$funcionario\_id",

&#x20;     total\_transacoes: { $sum: 1 }

&#x20;   }

&#x20; },

&#x20; { $sort: { total\_transacoes: -1 } },

&#x20; { $limit: 1 },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "vendedor\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$vendedor\_info" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     funcionario\_id: "$\_id",

&#x20;     vendedor: "$vendedor\_info.nome",

&#x20;     total\_transacoes: 1

&#x20;   }

&#x20; }

])

db.funcionarios.findOne({\_id:176})



5.9 Qual vendedor gerou mais receita para a empresa?



R: Também o Jonathon Taylor gerando uma receita total de R$71.582,80

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "produto\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$produto\_info" },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$funcionario\_id",

&#x20;     receita\_total: {

&#x20;       $sum: { $multiply: \["$quantidade", "$produto\_info.preco\_unitario"] }

&#x20;     }

&#x20;   }

&#x20; },

&#x20; { $sort: { receita\_total: -1 } },

&#x20; { $limit: 1 },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "vendedor\_info"

&#x20;   }

&#x20; },

&#x20; { $unwind: "$vendedor\_info" },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     funcionario\_id: "$\_id",

&#x20;     vendedor: "$vendedor\_info.nome",

&#x20;     receita\_total: { $round: \["$receita\_total", 2] }

&#x20;   }

&#x20; }

])



Nível 6: Operações de Atualização

6.1 Um novo departamento foi criado: Inovações. Ele será alocado no escritório "Wayne Offices". Adicione-o ao banco de dados.



Comando usado:

db.departamentos.insertOne({

&#x20; nome: "Inovações",

&#x20; escritorio\_id: db.escritorios.findOne({ nome: "Wayne Offices" }).\_id

})



6.2 O departamento de Inovações está sem funcionários. Transfira 2 funcionários do departamento de Tecnologia para Inovações.



Comando usado:

db.funcionarios.updateMany(

&#x20; { \_id: { $in: db.funcionarios.find({ departamento: "Tecnologia" }, { \_id: 1 }).limit(2).toArray().map(f => f.\_id) } },

&#x20; { $set: { departamento: "Inovações" } }

)



6.3 A empresa decidiu dar um aumento de 10% para todos os funcionários do departamento de Tecnologia. Atualize os salários.



Comando usado:

db.funcionarios.updateMany(

&#x20; { departamento: "Tecnologia" },

&#x20; { $mul: { salario: 1.10 } }

)



6.4 O funcionário "Bruce Ernst" foi promovido a "Senior Web Developer" e recebeu um aumento para $5.000. Atualize suas informações.



Comando usado:

db.funcionarios.updateOne(

&#x20; { nome: "Bruce Ernst" },

&#x20; { 

&#x20;   $set: { 

&#x20;     cargo: "Senior Web Developer", 

&#x20;     salario: 5000 

&#x20;   } 

&#x20; }

)



6.5 Adicione um novo suprimento ao escritório "Wayne Offices": 15 unidades de "Headsets" com preço unitário de $150 cada.



Comando usado:

db.escritorios.updateOne(

&#x20; { nome: "Wayne Offices" },

&#x20; { 

&#x20;   $push: { 

&#x20;     suprimentos: { 

&#x20;       item: "Headsets", 

&#x20;       quantidade: 15, 

&#x20;       preco\_unitario: 150 

&#x20;     } 

&#x20;   } 

&#x20; }

)



6.6 Todos os funcionários contratados antes de 1990 estão aposentando. Remova-os do banco de dados (CUIDADO: execute um find antes para ver quantos serão afetados!).



Comandos usados:

db.funcionarios.find({ data\_contratacao: { $lt: new Date("1990-01-01") } })

db.funcionarios.deleteMany({ data\_contratacao: { $lt: new Date("1990-01-01") } })





Nível 7: Análise Avançada com Agregações

7.1 Crie um relatório mostrando cada departamento com: nome do departamento, número de funcionários, salário total e média salarial.



Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$departamento",

&#x20;     total\_funcionarios: { $sum: 1 },

&#x20;     salario\_total: { $sum: "$salario" },

&#x20;     media\_salarial: { $avg: "$salario" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     departamento: "$\_id",

&#x20;     total\_funcionarios: 1,

&#x20;     salario\_total: 1,

&#x20;     media\_salarial: { $round: \["$media\_salarial", 2] }

&#x20;   }

&#x20; }

])



7.2 Liste os 3 cargos mais comuns na empresa e quantos funcionários ocupam cada cargo.



R:Web Developer, Cientista, Contabilidade

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$cargo\_id",

&#x20;     quantidade: { $sum: 1 }

&#x20;   }

&#x20; },

&#x20; { $sort: { quantidade: -1 } },

&#x20; { $limit: 3 },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "cargos",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "detalhes\_cargo"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     cargo\_id: "$\_id",

&#x20;     cargo: { $arrayElemAt: \["$detalhes\_cargo.titulo", 0] },

&#x20;     quantidade: 1

&#x20;   }

&#x20; }

])

db.cargos.find()



7.3 Encontre todos os funcionários que ganham acima da média salarial de seus respectivos departamentos.



R:Elisabrth Braddock, Den Raphaely, Matthew Weiss, Adam Fripp, Payam Kaufling, Shanta Vollman, Alexander Hunold, Samus Aran, Dick Grayson, John Russell, Karen Partners, Lucius Fox, Daniel Faviet, Spock Sarek, Shuri Udaku e Nancy Constantine

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $setWindowFields: {

&#x20;     partitionBy: "$departamento\_id",

&#x20;     output: {

&#x20;       media\_departamento: { $avg: "$salario" }

&#x20;     }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $match: {

&#x20;     $expr: { $gt: \["$salario", "$media\_departamento"] }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     primeiro\_nome: 1,

&#x20;     sobrenome: 1,

&#x20;     departamento\_id: 1,

&#x20;     salario: 1,

&#x20;     media\_departamento: { $round: \["$media\_departamento", 2] }

&#x20;   }

&#x20; }

])



7.4 Calcule a taxa de crescimento da empresa por ano (quantos funcionários foram contratados a cada ano).



R:1990 = 1

1991 = 1

1993 = 1

1994 = 8

1995 = 2

1996 = 4

1997 = 10

1998 = 6

1999 = 4

2000 = 1

2024 = 8

2026 = 1

Comando usado:

db.funcionarios.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: { $year: "$data\_contratacao" },

&#x20;     contratados: { $sum: 1 }

&#x20;   }

&#x20; },

&#x20; { $sort: { \_id: 1 } },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     ano: "$\_id",

&#x20;     contratados: 1

&#x20;   }

&#x20; }

])



7.5 Crie um ranking dos vendedores, mostrando: nome do vendedor, número de vendas realizadas e receita total gerada.



R:1- Jonathon Taylor, 4 vendas, R$71.582,80

2- Karen Partners, 4 vendas, R$30.563,65

3- Kimberly Grant, 3 vendas, R$27.238,26

4- John Russell, 4 vendas, R$22.552,92

5- Jack Livingston, 2 vendas, R$7.248,85

Comando usado:

db.vendas.aggregate(\[

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "produto\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $unwind: "$produto\_info"

&#x20; },

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$funcionario\_id",

&#x20;     numero\_vendas: { $sum: 1 },

&#x20;     receita\_total: { $sum: { $multiply: \["$quantidade", "$produto\_info.preco\_unitario"] } }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "funcionario\_info"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $unwind: "$funcionario\_info"

&#x20; },

&#x20; {

&#x20;   $sort: { receita\_total: -1 }

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     vendedor: { $concat: \["$funcionario\_info.primeiro\_nome", " ", "$funcionario\_info.sobrenome"] },

&#x20;     numero\_vendas: 1,

&#x20;     receita\_total: { $round: \["$receita\_total", 2] }

&#x20;   }

&#x20; }

])



7.6 Encontre os produtos que foram vendidos por apenas um vendedor.



R: Uniforme de Moléculas Instáveis por John Russell, Sentinelas do Bolívar Trask, Sabre de Luz (Mace Windu) e Fake Batarang por Kimberly Grant, Batarangs Oficiais por Jonathon Taylor e Laço da Honestidade por Karen Partners 

Comando usado: db.vendas.aggregate(\[

&#x20; {

&#x20;   $group: {

&#x20;     \_id: "$produto\_id",

&#x20;     vendedores: { $addToSet: "$funcionario\_id" }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $match: {

&#x20;     vendedores: { $size: 1 }

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "produtos",

&#x20;     localField: "\_id",

&#x20;     foreignField: "\_id",

&#x20;     as: "produto\_info"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $unwind: "$produto\_info"

&#x20; },

&#x20; {

&#x20;   $lookup: {

&#x20;     from: "funcionarios",

&#x20;     localField: "vendedores",

&#x20;     foreignField: "\_id",

&#x20;     as: "funcionario\_info"

&#x20;   }

&#x20; },

&#x20; {

&#x20;   $unwind: "$funcionario\_info"

&#x20; },

&#x20; {

&#x20;   $project: {

&#x20;     \_id: 0,

&#x20;     produto\_id: "$\_id",

&#x20;     produto: "$produto\_info.nome",

&#x20;     vendedor: { $concat: \["$funcionario\_info.primeiro\_nome", " ", "$funcionario\_info.sobrenome"] }

&#x20;   }

&#x20; }

])



