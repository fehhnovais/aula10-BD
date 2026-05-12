fernanda
4025109

use aula10

db.cursos.insertOne({
  nome: "Curso de MongoDB",
  categoria: "Banco de Dados",
  modulos: [
    {
      nome: "Introdução ao MongoDB",
      carga_horaria: 5
    },
    {
      nome: "Consultas e Filtros",
      carga_horaria: 8
    },
    {
      nome: "Aggregation Framework",
      carga_horaria: 6
    }
  ]
})

db.createCollection("instrutores")

db.instrutores.insertOne({
  _id: 1,
  nome: "Carlos Silva",
  especialidade: "Banco de Dados"
})

db.cursos.insertOne({
  nome: "Curso Avançado de MongoDB",
  categoria: "Banco de Dados",
  instrutor_id: 1
})

db.createCollection("clientes")

db.clientes.insertMany([
  {
    nome: "Fernanda",
    idade: 22,
    cidade: "São Paulo",
    email: "fernanda@email.com"
  },
  {
    nome: "Carlos",
    idade: 18,
    cidade: "Rio de Janeiro"
  },
  {
    nome: "Julia",
    idade: 27,
    cidade: "São Paulo",
    email: "julia@email.com"
  }
])

db.clientes.find({
  email: { $exists: true }
})

db.clientes.find({
  idade: { $gte: 21 }
})

db.clientes.find({
  cidade: "São Paulo",
  idade: { $lt: 30 }
})

db.createCollection("vendas")


db.vendas.insertMany([
  {
    produto: "Webcam",
    categoria: "Periféricos",
    quantidade: 3,
    preco_unitario: 200,
    status: "concluída"
  },
  {
    produto: "Mouse",
    categoria: "Periféricos",
    quantidade: 5,
    preco_unitario: 100,
    status: "concluída"
  },
  {
    produto: "Monitor",
    categoria: "Hardware",
    quantidade: 2,
    preco_unitario: 900,
    status: "pendente"
  }
])

db.vendas.aggregate([
  {
    $match: {
      status: "concluída"
    }
  },
  {
    $group: {
      _id: "$categoria",
      total_quantidade: {
        $sum: "$quantidade"
      }
    }
  }
])

[
  {
    _id: 'Periféricos',
    total_quantidade: 8
  }
]

