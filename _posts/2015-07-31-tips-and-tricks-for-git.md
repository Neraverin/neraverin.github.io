---
layout: post
title: "Маленькие полезности для Git"
date: 2015-07-31 13:29:00 +0300
wordpress_id: 85
---
<div style="text-align: justify;">
<img src="{{ site.baseurl }}/assets/uploads/2015/07/git-logo.png" alt="Логотип Git" width="910" height="380" class="aligncenter size-full wp-image-305" />
Это вторая статья, источником которой служат мои презентации для отдела разработки ПО в нашей компании в конце 2014 года. В ней я расскажу о маленьких хитростях при работе с git, которые не очень хорошо известны.
<h2>Posh-git</h2>
Posh-git это набор фантастических скриптов для работы с git в PowerShell. Многие программисты в Windows используют графический интерфейс для Git, например, TortoiseGit. А с появлением поддержки Git в Visual Studio использовать его стало еще проще.

Я же привык пользоваться консольным клиентом git. Наверняка сказываются многие часы работы с git в linux. Раз уж я заговорил о консоли, не могу не отметить отличную работу, которую проделала Microsoft при разработке своего Powershell. Совместимость с командами linux терминала - это просто гениальная идея. Надеюсь, что в будущих версиях прикрутят работу через pipe и grep.

Вернемся к posh-git. Если вы используете Chocolatey (см. <a href="{{ site.baseurl }}/2015/07/chocolatey/">предыдущий пост</a>), то для установки надо просто выполнить
<span style="color: #38761d;">cinst -y poshgit</span>

<!--more-->

После установки просто перезапустите PowerShell и заходите в папку с вашим репозиторием.

<img src="{{ site.baseurl }}/assets/uploads/2015/07/posh-git-rep.png" alt="Posh-git внутри репозитория" width="647" height="237" class="aligncenter size-full wp-image-296" />


Posh-git показывает нам имя ветки, в которой мы находимся, а также количество новых файлов. Если мы решим добавить один файл в коммит, то увидим следующее:

<img src="{{ site.baseurl }}/assets/uploads/2015/07/posh-git-add.png" alt="Posh-git после добавления файла" width="817" height="129" class="aligncenter size-full wp-image-297" />

А после того как сделаем сам коммит:

<img src="{{ site.baseurl }}/assets/uploads/2015/07/posh-git-commit.png" alt="Posh-git после коммита" width="772" height="93" class="aligncenter size-full wp-image-298" />

Как видите, цвет ветки изменился, так как мы удалились от состояния ветки на нашем remote.
И это только маленький кусочек того, что добавляет Posh-git. Все цвета настраиваются по вашему вкусу. Про их настройку можено почитать <a href="http://davidzych.com/coloring-your-posh-git-output/" target="_blank">тут</a>.

В общем, категорически рекомендую всем, кто работает с Git. Кстати, для linux тоже есть подобная штука.

<h2>Где поиграться с git</h2>
Когда в компанию приходят новые сотрудники незнакомые с git, то я всегда им предлагаю <a href="http://pcottle.github.io/learnGitBranching/?NODEMO" target="_blank">этот</a> сайт. На мой взгляд у него есть ряд преимуществ, перед простым проделыванием тестовых заданий на знание git:
<ul style="text-align: justify;">
	<li>Отличные лабораторные работы</li>
	<li>Можно сразу увидеть результат работы</li>
	<li>Для работы нужен только браузер</li>
	<li>На русском</li>
</ul>
Вы просто пишите нужные комманды в консоли и сразу видите ваш результат. Выглядит это так:

<img src="{{ site.baseurl }}/assets/uploads/2015/07/learn-git.png" alt="Обучение git" width="957" height="444" class="aligncenter size-full wp-image-299" />

<h2>Alias</h2>
Alias - это просто сокращения для команд git. Штука в общем-то широко известная, оданко мало кто её настраивает. На мой взгляд создавать alias на команды типа commit это бессмысленно и беспощадно. Однако, добавить alias на git log просто необходимо.

Конечно, если вы используете различные GUI для git, то эти alias вам не нужны. Но если вы так же как и я предпочитаете работать в консоли, то они могут вам пригодиться.

Я советую вам настроить следующие:
<h4>ls = log -C --stat --decorate</h4>
Этот alias будет показывать имена веток, тагов и другую информацию рядом с хэшем коммита.

<img src="{{ site.baseurl }}/assets/uploads/2015/07/alias1.png" alt="Первый Alias" width="909" height="199" class="aligncenter size-full wp-image-301" />

<h4>lsp = log -C --stat -p --decorate</h4>
Этот alias будет отображать нам изменения прямо в логе.

<img src="{{ site.baseurl }}/assets/uploads/2015/07/alias2-1024x483.png" alt="Второй Alias" width="648" height="306" class="aligncenter size-large wp-image-302" />

<h4> lg = log --graph --all</h4>
Этот alias будет отображать дерево коммитов с помощью псевдографики.

<img src="{{ site.baseurl }}/assets/uploads/2015/07/alias3.png" alt="Третий Alias" width="806" height="485" class="aligncenter size-full wp-image-303" />

<h2>Приятные мелочи</h2>
Исправление опечаток. Тут даже пояснять ничего не надо. Просто выполните:
<span style="color: #38761d;">     $ git config --global help.autocorrect 1</span>

И тогда <span style="color: #38761d;">$ git statu</span> будет воспринят как <span style="color: #38761d;">git status</span>. Мелочь, а приятно.

<a href="https://github.com/github/gitignore">https://github.com/github/gitignore</a> - Содержит 116 шаблонов для .gitinore для различных сред программирования и языков программирования.

Вот и всё на сегодня. Надеюсь будет кому-нибудь полезно.
</div>
