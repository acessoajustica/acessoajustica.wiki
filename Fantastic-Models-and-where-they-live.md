The '**[ability](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/ability.rb)**' model is used by the CanCan Gem which is in charge of 
PERMISSIONS. The 'manage' permission is the highest one.

The '**[atendimento](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/atendimento.rb)**' model is by far the most complex and has several
interdependencies:

- Binds '**[cliente](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/cliente.rb)**' and '**[estagiario](https://github.com/acessoajustica/acessoajustica/blob/master/app/models/estagiario.rb)**'.
- Has an unique '**atendimento_type**', which is this class' specialization.
- At this moment, these specializations are not yet implemented.
    - Check ERD Image (link here !!!).
- 'atendimento_resultado' is part of the business logic. It would be
great if you implemented it.
- '**especialidade**' might be better descripted as a tag associated to '**atendimento**'
in the context of this relationship, because each '**atendimento**' belongs to 
'**estagiario**'s and '**estagiario**' has a '**especialidade**', so you can query the 
'**atendimento**' binded to the '**estagiario**'s which have this given
'**especialidade**', so it's said that '**atendimento**' belongs to '**especialidades**'. 

Also, the method 'canTakeMe?' describes 'atendimento's which are not assigned 
to an 'estagiario'.

The '**cliente**' model is an specialization of '**pessoa**', which we still will get 
to here, it also has the following interdepencies:

- '**estado_civil**' is not yet implemented.
- '**moradia_type**' and 'profissao_type' are just fields in the '**cliente**' form.

The '**estagiario**' model is a specialization of user and each '**estagiario**' can
be a '**diretor**', that's why there's the method is_diretor. We may want to check
the ERD.


