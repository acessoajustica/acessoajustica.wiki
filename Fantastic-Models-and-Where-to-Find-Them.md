If you don't know the reference, stop everything and [watch it](http://www.imdb.com/title/tt3183660/)!

The [Ability](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/ability.rb) model is used by the CanCan Gem which is in charge of 
PERMISSIONS. The 'manage' permission is the highest one.

The [Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb) model is by far the most complex and has several
interdependencies:

- Binds [Cliente](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/cliente.rb) and [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb).
- Has an unique [AtendimentoType](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento_type.rb), which is this class' specialization.
- At this moment, these specializations are not yet implemented.
    - Check our [Entity-Relationship Diagram (ERD)](https://github.com/acessoajustica/acessoajustica/blob/develop/docs/DJ_conceptual_model.pdf).
- [AtendimentoResultado](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento_resultado.rb) is part of the business logic. It would be
great if you implemented it.
- [Especialidade](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/especialidade.rb) might be better descripted as a tag associated to [Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb)
in the context of this relationship, because each [Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb) belongs to 
[Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb)s and [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb) has a [Especialidade](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/especialidade.rb), so you can query the 
[Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb) binded to the [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb)s which have this given
[Especialidade](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/especialidade.rb), so it's said that [Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb) belongs to [Especialidade](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/especialidade.rb). 

Also, the method `canTakeMe?` describes [Atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb)s which are not assigned 
to an [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb).

The [Cliente](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/cliente.rb) model is an specialization of [Pessoa](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/pessoa.rb), which we still will get 
to here, it also has the following interdepencies:

- [EstadoCivil](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estado_civil.rb) is not yet implemented.
- [MoradiaType](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/moradia_type.rb) and [ProfissaoType](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/profissao_type.rb) are just fields in the [Cliente](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/cliente.rb) form.

The [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb) model is a specialization of user and each [Estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb) can
be a Diretor, that's why there's the method `is_diretor`. We may want to check
the [ERD](https://github.com/acessoajustica/acessoajustica/blob/develop/docs/DJ_conceptual_model.pdf).


