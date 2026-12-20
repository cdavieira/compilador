- [ ] atualizar readme
- [ ] criar nova testes unitarios para os modulos do projeto (ScopeManager, FuncTable, ...)
- [x] renomear pasta 'tests' para 'usecases'
- [x] create new docs/ files explaining how the compilation works, how the backend
      works, how the lexer/parser works, ...

???

- [ ] fazer o bind correto de variaveis do tipo string e array
- [ ] checar se a redeclaração de uma funcao nao conflita com a lista de parametros
- [ ] remove code ambiguity in llvm.c (there's a lot!)
- [x] criar llvm_printf (que se encarregará de chamar a funcao indent())
- [x] criar macro/funcao que encapsule a adição de comentários no arquivo .ll final
- [ ] fazer algo como: llvm_new_reg(ltype) em vez do macro podre
- [ ] implementar ponteiro?
- [ ] criar função separada para o funcbody lol
- [ ] criar função separada no parser.y que se encarregue de criar um NODE_BLOCK
- [ ] portar todas as ocorrencias da variavel 'isarray' no arquivo backend/llvm.c
      para serem inicializadas usando a função 'ast_is_array' (em vez de logica
      espaghetti)
- [ ] corrigir praticas de codigo ruins (como algumas já descritas) do backend/llvm.c
- [ ] problema/duvida: como impedir de adicionar duplicatas de função durante a
      construção da AST? (muitas vezes não é possível saber uma função cuja
      declaração é adicionada na AST será definida mais tarde no arquivo, situação
      essa que iria necessitar substituir/remover o Nó de declaração da função da AST)

21/03

- [*] fazer o dump da string table
- [*] terminar as conversoes
- [*] terminar as operacoes binarias (<, >)
- [*] implementar printf
- [*] testar tudo
- [*] começar funcoes

22/03

- [*] if/while
- [*] fazer dump das funcoes definidas pelo programador
- [*] fazer definição de multiplas funcoes
- [*] fazer chamada de funcoes
- [*] fazer frame/context manager (para recursividade, ainda não 100% funcional)

23/03

- [*] recursão de funções implementada e testada
- [*] consertar inicialização de variaveis globais
- [ ] arrays
- [ ] implementar scanf
