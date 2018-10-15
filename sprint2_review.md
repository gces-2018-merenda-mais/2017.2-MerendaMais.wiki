# Relatório sprint 2

## Estado das issues

- [ ] Refatorar tela de inserir localização de uma reunião (#167)
- [x] Colocar ícone no app (#180)
- [ ] [Débito sprint 1] Validação dos campos (#166)

## Ações tomadas pela equipe

O tempo de 4 horas por semana na sala de aula se mostrou deveras insuficiente para a equipe, considerando a curva de aprendizado e diversos outros fatores, como falta dos membros. A equipe então passou a dedicar mais tempo - alguns já o faziam - para a matéria fora da sala de aula.

Essa ação será mantida até a equipe conseguir produzir o necessário no período da aula.

## Comentários das issues

### #180 Colocar ícone no app:

- Não foi uma issue que se mostrou trabalhosa. Porém sua realização ajudará bastante quando formos refatorar o front-end da aplicação.

- O 'novo' ícone da aplicação não recebeu feedback suficiente para ser considerado uma _arte final_, porém como não havia nenhum outro anteriormente, serve como base para se fazer melhorias.

- Necessária validação com o cliente. Provavelmente terá de ser refeito já que a equipe do semestre passado disse que o cliente pretendia realizar mudanças significativas no visual do aplicativo.

- O ícone da aplicação que aparece no menu de aplicativos do android aparentemente não está sendo exportado.

- Não foi testado em iOS.

- Comparação dos esquemas de cores novo versus antigo:

  - Novo:

    ![merenda-mais](images/merenda-mais.png)

  - Antigo:

    ![merenda-mais-2](images/merenda-mais-2.png)

Outras imagens relacionadas à issue:

![54aae1b2-392e-4fb5-bea8-2dad4eaf8428](images/54aae1b2-392e-4fb5-bea8-2dad4eaf8428.jpeg)

![282b4cc7-7c2e-4162-8664-e2683b1e7cb6](images/282b4cc7-7c2e-4162-8664-e2683b1e7cb6.jpeg)

![a1826ec8-73f3-4059-809a-5db0bad4f5a5](images/a1826ec8-73f3-4059-809a-5db0bad4f5a5.jpeg)

![b205bd3a-09ff-4175-ba2b-638d8eb36cd1](images/b205bd3a-09ff-4175-ba2b-638d8eb36cd1.jpeg)

### #167 Refatorar tela de inserir localização de uma reunião:

- Durante o estudo da estrutura da aplicação para a realização das atividades referentes à issue, foi visto que haviam começado a resolver essa issue em uma branch chamada `US19-ScheduleMeeting`, porém esta branch está parada desde 28 de Novembro de 2017, com 435 commits atrás da master.

- Foi diagnosticado tambem que o projeto está correndo em um ambiente node=6.11.2 e npm=3.10.10, e as versões LTS mais recentes são `node 8.12.0` e `npm 6.4.1`. Ambas as dependências terão sua manutenção suspensa em abril de 2019 [fonte](https://github.com/nodejs/Release#release-schedule).

- Também foi diagnosticado que a funcionalidade de escolha de localização para a reunião, no formulário em questão, não  está implementada na branch master. O botão, como mostrado abaixo, possui uma action para o click que executa uma arrow function vazia.

  ``````text
  // ScheduleMeeting.js
  ...
  456         <View>
  457           <View style={styles.Container}>
  458             <TouchableOpacity
  459               key="openMeetingMap"
  460               style={styles.button}
  461               onPress={() => {}} // empty arrow function
  462             >
  463               <Text style={styles.buttonText}>Escolher Localização</Text>
  464             </TouchableOpacity>
  465           </View>
  ...
  ``````

### #166 Validação dos campos:

