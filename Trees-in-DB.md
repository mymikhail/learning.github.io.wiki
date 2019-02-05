<article class="news-detail" itemscope="" itemtype="http://schema.org/BlogPosting">
  <h1 class="news-title" itemprop="name headline">
    Способы хранения деревьев в реляционных базах данных
  </h1>
  <div class="news-item__date">
    <time datetime="2017-10-20T08:40:27+06:00" itemprop="datePublished">
      
      
      20 октября 2017
    </time>
  </div>
  
  <div class="news-item__authors">
    <span itemprop="author" itemscope="" itemtype="http://schema.org/Person"><span itemprop="name">Алена Колесникова</span></span>
  </div>
  
  
  <div class="news-item__tags icon-tag">
    
    <a href="#">RDBMS,</a>
    
    <a href="#">Моделирование</a>
    
    <a href="#">данных</a>
    
  </div>
  
  <div class="text" itemprop="articleBody">
    <p>Древовидные структуры данных являются одним из способов представления иерархической структуры и встречаются во многих предметных областях. Данная статья на простом примере рассматривает четыре наиболее популярных способа представления деревьев в реляционной базе данных.</p>

<!--more-->

<p>Представление и хранение данных в виде дерева - часто встречающаяся задача в разработке программного обеспечения:</p>
<ul>
  <li>XML/Markup синтаксические анализаторы, например Apache Xerces и Xalan XSLT, используют деревья;</li>
  <li>в основе формата PDF лежит дерево: корневой узел (root node) -&gt; узел каталога (catalog node) -&gt; узлы страниц (page nodes) -&gt; узлы дочерних страниц (child page nodes). Обычно формат PDF в памяти представляют как сбалансированное дерево;</li>
  <li>многие научные и игровые программы применяют деревья решений, возможных вариантов, наборов поведения игроков. Например, шахматные программы строят огромные деревья возможных решений, библиотека визуализации Flare (<a href="http://flare.prefuse.org/">http://flare.prefuse.org/</a>) широко использует остовные деревья, с помощью деревьев решений брокеры определяют участвовать ли в торге.</li>
</ul>

<p>Древовидные структуры данных являются одним из способов представления иерархической структуры и встречаются во многих предметных областях:</p>
<ul>
  <li>двоичное дерево в информатике,</li>
  <li>филогенетическое дерево в биологии,</li>
  <li>финансовая пирамида в бизнесе,</li>
  <li>структура декомпозиции работ в управлении проектами;</li>
  <li>с помощью деревьев моделируют многоуровневые связи вида “главный - подчиненный”, “предок - потомок”, “целое - часть”, “общее - частное”.</li>
</ul>

<p>Рассмотрим четыре наиболее популярных способа хранения деревьев в реляционной базе данных. В качестве примера возьмем каталог строительных материалов (рис. 1) и СУБД Postgres 9.6.</p>

<p><img src="/assets/img/2017-10-20/domain.png" alt="Каталог строительных материалов."></p>

<p>Рис 1. Каталог строительных материалов.</p>

<blockquote>
  <p>В теории графов деревом называется связный граф без циклов, в то время как лесом называется произвольный граф (возможно, несвязный) без циклов. Описываемые в данной статье методы могут без ограничения общности применяться для хранения как деревьев, так и лесов.</p>
</blockquote>

<h2 id="1-Список-смежности-adjacency-list">1. Список смежности (Adjacency List)</h2>

<p>В теории графов списки смежности - один из способов представления графа, в котором для каждой вершины хранится список смежных с ней вершин. В случае дерева, если рассматривать все ребра как направленные от дочерних вершин к родительским, такие списки вырождаются в единственное значение, которое можно хранить вместе с самой вершиной. Этот способ хранения является самым часто встречающимся и интуитивно понятным: таблица ссылается сама на себя (рис. 2). Корневые узлы записываются с пустой ссылкой на предка (<code class="highlighter-rouge">NULL</code>).</p>

<p><img src="/assets/img/2017-10-20/adjacency.png" alt="Использование списка смежности"></p>

<p>Рис. 2. Использование списка смежности</p>

<p>В этом способе для выполнения наиболее популярных выборок данных требуется поддержка рекурсивных запросов. PostgreSQL поддерживает такой вид запросов, в случае, если СУБД их не поддерживает, то выборки придется строить с помощью временных таблиц и хранимых процедур. Рассмотрим примеры запросов.</p>

<p>Выборка поддерева по заданному узлу:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">WITH</span> <span class="k">RECURSIVE</span> <span class="n">sub_category</span><span class="p">(</span><span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="p">)</span> <span class="k">AS</span> <span class="p">(</span>
	<span class="k">SELECT</span> <span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">1</span> <span class="cm">/* код заданного узла поддерева */</span>
	<span class="k">UNION</span> <span class="k">ALL</span> 
	<span class="k">SELECT</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">name</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="o">+</span><span class="mi">1</span>
	<span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">c</span><span class="p">,</span> <span class="n">sub_category</span> <span class="n">sc</span>
	<span class="k">WHERE</span> <span class="k">c</span><span class="p">.</span><span class="n">parent_code</span> <span class="o">=</span> <span class="n">sc</span><span class="p">.</span><span class="n">code</span>  
<span class="p">)</span>
<span class="k">SELECT</span> <span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span> <span class="k">FROM</span> <span class="n">sub_category</span><span class="p">;</span>
</code></pre>
</div>

<p>Путь к узлу от корня:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">WITH</span> <span class="k">RECURSIVE</span> <span class="n">sub_category</span><span class="p">(</span><span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="p">)</span> <span class="k">AS</span> <span class="p">(</span>
	<span class="k">SELECT</span> <span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">5</span> <span class="cm">/* код узла */</span>
	<span class="k">UNION</span> <span class="k">ALL</span> 
	<span class="k">SELECT</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">name</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="o">+</span><span class="mi">1</span>
	<span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">c</span><span class="p">,</span> <span class="n">sub_category</span> <span class="n">sc</span>
	<span class="k">WHERE</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="n">sc</span><span class="p">.</span><span class="n">parent_code</span>  
<span class="p">)</span>
<span class="k">SELECT</span> <span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="p">(</span><span class="k">SELECT</span> <span class="k">max</span><span class="p">(</span><span class="k">level</span><span class="p">)</span> <span class="k">FROM</span> <span class="n">sub_category</span><span class="p">)</span> <span class="o">-</span> <span class="k">level</span> <span class="k">AS</span> <span class="n">distance</span> <span class="k">FROM</span> <span class="n">sub_category</span><span class="p">;</span>
</code></pre>
</div>

<p>Проверка, входит ли узел дерева Cement (code=5) в Construction Material/Fixtures(code=1):</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">WITH</span> <span class="k">RECURSIVE</span> <span class="n">sub_category</span><span class="p">(</span><span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="p">)</span> <span class="k">AS</span> <span class="p">(</span>
	<span class="k">SELECT</span> <span class="n">code</span><span class="p">,</span> <span class="n">name</span><span class="p">,</span> <span class="n">parent_code</span><span class="p">,</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">5</span> <span class="cm">/* код проверяемого элемента */</span>
	<span class="k">UNION</span> <span class="k">ALL</span> 
	<span class="k">SELECT</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">name</span><span class="p">,</span> <span class="k">c</span><span class="p">.</span><span class="n">parent_code</span><span class="p">,</span> <span class="k">level</span><span class="o">+</span><span class="mi">1</span>
	<span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">c</span><span class="p">,</span> <span class="n">sub_category</span> <span class="n">sc</span>
	<span class="k">WHERE</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="n">sc</span><span class="p">.</span><span class="n">parent_code</span>  
<span class="p">)</span> 
<span class="k">SELECT</span> <span class="k">CASE</span> <span class="k">WHEN</span> <span class="k">exists</span><span class="p">(</span><span class="k">SELECT</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">sub_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">2</span> <span class="cm">/*код корня поддерева, куда проверяется вхождение*/</span><span class="p">)</span>
	<span class="k">THEN</span> <span class="s1">'true'</span> 
	<span class="k">ELSE</span> <span class="s1">'false'</span> 
	<span class="k">END</span>
</code></pre>
</div>

<p><strong><em>Преимуществами</em></strong> этого метода являются:</p>
<ul>
  <li>интуитивное представление данных (пары значений code, parent_code однозначно соответствуют ребрам дерева);</li>
  <li>при использовании списка смежности нет избыточности хранения, не требуется дополнительная поддержка целостности, кроме ссылочной (и, при необходимости, для предотвращения возникновения циклов);</li>
  <li>уровень вложенности дерева не ограничен;</li>
  <li>быстрые и простые операции вставки, перемещения и удаления узлов дерева, так как они не требуют изменений других узлов дерева.</li>
</ul>

<p>К <strong><em>недостаткам</em></strong> можно отнести:</p>
<ul>
  <li>необходимость использовать рекурсию для выборки всех потомков или предков узла, определения его уровня и количества потомков; данный способ хранения требует поддержки специфических функций СУБД и не может быть реализован эффективно в том случае, если СУБД такие функции не <a href="https://en.wikipedia.org/wiki/Comparison_of_relational_database_management_systems#Database_capabilities">поддерживает</a>. В случаях, когда использование рекурсии является невозможным или непроизводительным, часть преимуществ списка смежности может быть достигнута при помощи одноуровневой таблицы (<a href="https://evolt.org/node/4047#table">flat table</a>).</li>
</ul>

<h2 id="2-Подмножества-subsets">2. Подмножества (Subsets)</h2>
<blockquote>
  <p>Также <strong>closure table</strong> (таблица связей) или <strong>bridge table</strong> (соединительная таблица).</p>
</blockquote>

<p>В этом способе хранения дерево представляется в виде вложенных подмножеств, корневой узел содержит в себе все подмножества первого уровня, которые в свою очередь включают подмножества второго уровня, и так далее (рис. 3).</p>

<p><img src="/assets/img/2017-10-20/subsets.png" alt="Представления дерева в виде вложенных подмножеств"></p>

<p>Рис 3. Представление дерева в виде вложенных подмножеств</p>

<p>Для хранения дерева таким способом понадобятся две таблицы: в одну таблицу записываются все подмножества (таблица <code class="highlighter-rouge">goods_category</code>, рис. 4), во вторую - список вхождений каждого подмножества в другие, а также их уровни (таблица <code class="highlighter-rouge">subset</code>, рис. 4).</p>

<p><img src="/assets/img/2017-10-20/subsets-db.png" alt="Использование подмножеств"></p>

<p>Рис. 4. Использование подмножеств</p>

<p>Таким образом, для каждого нового узла в таблицу <code class="highlighter-rouge">subset</code> необходимо добавить количество записей, равное уровню вложенности этого узла. Нетрудно заметить, что количество записей растет в арифметической прогрессии, но и типовые запросы становятся короче и работают быстрее, чем в предыдущем способе.</p>

<p>Выборка поддерева по заданному узлу:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="n">name</span><span class="p">,</span> <span class="n">set_code</span><span class="p">,</span> <span class="n">subset_code</span><span class="p">,</span> <span class="k">level</span> <span class="k">FROM</span> <span class="n">subset</span> <span class="n">s</span>
    <span class="k">LEFT</span> <span class="k">JOIN</span> <span class="n">goods_category</span> <span class="k">c</span> <span class="k">ON</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="n">s</span><span class="p">.</span><span class="n">set_code</span>
<span class="k">WHERE</span> <span class="n">subset_code</span> <span class="o">=</span> <span class="mi">1</span> <span class="cm">/* корень поддерева */</span>
<span class="k">ORDER</span> <span class="k">BY</span> <span class="k">level</span><span class="p">;</span>
</code></pre>
</div>

<p>Путь к узлу от корня</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="n">name</span><span class="p">,</span> <span class="n">set_code</span><span class="p">,</span> <span class="n">subset_code</span><span class="p">,</span> <span class="k">level</span> <span class="k">FROM</span> <span class="n">subset</span> <span class="n">s</span>
    <span class="k">LEFT</span> <span class="k">JOIN</span> <span class="n">goods_category</span> <span class="k">c</span> <span class="k">ON</span> <span class="k">c</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="n">s</span><span class="p">.</span><span class="n">subset_code</span>
<span class="k">WHERE</span> <span class="n">set_code</span> <span class="o">=</span> <span class="mi">3</span> <span class="cm">/* узел */</span>
<span class="k">ORDER</span> <span class="k">BY</span> <span class="k">level</span><span class="p">;</span>
</code></pre>
</div>

<p>Проверка, входит ли Blocks (code=3) в Construction Material/Fixtures(code=1):</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="k">CASE</span> 
    <span class="k">WHEN</span> <span class="k">exists</span><span class="p">(</span><span class="k">SELECT</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">subset</span> 
                <span class="k">WHERE</span> <span class="n">set_code</span> <span class="o">=</span> <span class="mi">3</span> <span class="k">AND</span> <span class="n">subset_code</span> <span class="o">=</span> <span class="mi">1</span><span class="p">)</span>
	<span class="k">THEN</span> <span class="s1">'true'</span> 
	<span class="k">ELSE</span> <span class="s1">'false'</span> 
	<span class="k">END</span>
</code></pre>
</div>

<p>При перемещении или вставке узла целостность данных сохраняется за счет триггеров, которые перезаписывают связанные с изменяемым узлом записи.</p>

<p><strong><em>Главное достоинство</em></strong> метода подмножеств - быстрые, простые, не рекурсивные операции с деревом: выборка поддерева, всех предков узла, определение количества потомков узла и его уровня.</p>

<p>К <strong><em>недостаткам</em></strong> относятся:</p>
<ul>
  <li>относительно неинтуитивное представление данных (восприятие усложняется из-за наличия избыточных связей между непрямыми потомками),</li>
  <li>избыточность хранения,</li>
  <li>использование триггеров для поддержки целостности данных;</li>
  <li>операции перемещения и вставки узлов в методе подмножеств сложнее, чем при использовании таблицы смежности. Для вставки нового узла придется добавить новые записи для всех его дочерних узлов, а при перемещении узла придется обновить записи у его предков и потомков.</li>
</ul>

<h2 id="3-Вложенные-множества-nested-sets">3. Вложенные множества (Nested sets)</h2>

<p>Идея этого метода заключается в хранении маршрута обхода дерева в префиксном порядке. В этом случае сначала посещается корень дерева, затем узлы левого поддерева в префиксном порядке, после - узлы правого поддерева также в префиксном порядке. Порядок обхода хранится в двух дополнительных полях <code class="highlighter-rouge">left_key</code> и <code class="highlighter-rouge">right_key</code>. В поле <code class="highlighter-rouge">left_key</code> записывается порядковый номер при входе в поддерево, а в <code class="highlighter-rouge">right_key</code> порядковый номер при выходе из поддерева (рис 5). Таким образом, номера потомков всегда располагаются в интервале между соответствующими номерами предка, независимо от их уровня относительно друг друга. Пользуясь этим свойством при составлении типовых запросов к дереву, можно легко обойтись без рекурсии.</p>

<p><img src="/assets/img/2017-10-20/nested-sets.png" alt="Использование вложенных множеств"></p>

<p>Рис. 5 Использование вложенных множеств</p>

<p>Выборка поддерева по заданному узлу:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">WITH</span> <span class="n">root</span> <span class="k">AS</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">left_key</span><span class="p">,</span> <span class="n">right_key</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">2</span> <span class="cm">/*код узла*/</span><span class="p">)</span>
<span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category</span>
    <span class="k">WHERE</span> <span class="n">left_key</span> <span class="o">&gt;=</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">left_key</span> <span class="k">FROM</span> <span class="n">root</span><span class="p">)</span> 
        <span class="k">AND</span> <span class="n">right_key</span> <span class="o">&lt;=</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">right_key</span> <span class="k">FROM</span> <span class="n">root</span><span class="p">)</span>
<span class="k">ORDER</span> <span class="k">BY</span> <span class="k">level</span><span class="p">;</span>
</code></pre>
</div>

<p>Путь к узлу от корня:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">WITH</span> <span class="n">node</span> <span class="k">AS</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">left_key</span><span class="p">,</span> <span class="n">right_key</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">code</span><span class="o">=</span><span class="mi">8</span> <span class="cm">/*код узла*/</span><span class="p">)</span>
<span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category</span>
    <span class="k">WHERE</span> <span class="n">left_key</span> <span class="o">&lt;=</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">left_key</span> <span class="k">FROM</span> <span class="n">node</span><span class="p">)</span> 
        <span class="k">AND</span> <span class="n">right_key</span> <span class="o">&gt;=</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">right_key</span> <span class="k">FROM</span> <span class="n">node</span><span class="p">)</span>
<span class="k">ORDER</span> <span class="k">BY</span> <span class="k">level</span><span class="p">;</span>
</code></pre>
</div>

<p>Проверка, входит ли Blocks (code=3) в Construction Material/Fixtures(code=1):</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="k">CASE</span> 
    <span class="k">WHEN</span> <span class="k">exists</span><span class="p">(</span><span class="k">SELECT</span> <span class="mi">1</span> <span class="k">from</span> <span class="n">goods_category</span> <span class="k">AS</span> <span class="n">gc1</span><span class="p">,</span> <span class="n">goods_category</span> <span class="n">gc2</span> 
        <span class="k">WHERE</span> <span class="n">gc1</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="mi">1</span> 
            <span class="k">AND</span> <span class="n">gc2</span><span class="p">.</span><span class="n">code</span> <span class="o">=</span> <span class="mi">3</span> 
            <span class="k">AND</span> <span class="n">gc1</span><span class="p">.</span><span class="n">left_key</span> <span class="o">&lt;=</span> <span class="n">gc2</span><span class="p">.</span><span class="n">left_key</span> 
            <span class="k">AND</span> <span class="n">gc1</span><span class="p">.</span><span class="n">right_key</span> <span class="o">&gt;=</span> <span class="n">gc2</span><span class="p">.</span><span class="n">right_key</span><span class="p">)</span>
    <span class="k">THEN</span> <span class="s1">'true'</span>
    <span class="k">ELSE</span> <span class="s1">'false'</span>
<span class="k">END</span>
</code></pre>
</div>

<p><strong><em>Положительными сторонами</em></strong> метода вложенных множеств можно назвать быстрые и простые операции выборки всех потомков, предков узла, их количества и уровня без использования рекурсии.</p>

<p><strong><em>Основная сложность</em></strong> этого способа - необходимость переопределения порядка обхода при добавлении нового или перемещении существующего узла. Так, если добавить новый элемент в самый нижний уровень, то придется обновить поля <code class="highlighter-rouge">left_key</code> и <code class="highlighter-rouge">right_key</code> у всех узлов, которые находится “правее” и ”выше”, что, фактически, означает пересчет всего маршрута по дереву. Можно сократить количество обновлений маршрута обхода, если нумеровать <code class="highlighter-rouge">left_key</code> и <code class="highlighter-rouge">right_key</code> с некоторым интервалом, например, вместо “1” и “20” “10 000” и “200 000” соответственно. Это позволит вставить новый узел без полной перенумерации всех последующих. Аналогичным образом можно использовать в качестве <code class="highlighter-rouge">left_key</code> и <code class="highlighter-rouge">right_key</code> дробные числа.</p>

<h2 id="4-Материализованные-пути-materialized-paths">4. Материализованные пути (Materialized paths)</h2>
<blockquote>
  <p>Также <strong>lineage column</strong> (столбец преемственности)</p>
</blockquote>

<p>Суть метода состоит в том, чтобы хранить полный путь от вершины до узла в явном виде в качестве первичного ключа (рис 6). Материализованные пути являются очень наглядным способом кодирования элементов дерева: каждый узел имеет интуитивно понятное значение, код узла и его части несут смысловую нагрузку. Это свойство является важным для классификаций, предназначенных для широкого пользования, таких как, справочник медицинских диагнозов, универсальная десятичная классификация (УДК), используемая в научных статьях, ее зарубежная коллега PACS (Physics and Astronomy Classification Scheme).  Запросы при использовании этого метода выглядят лаконичными, но не всегда эффективны, так как часто используют поиск по подстроке.</p>

<p><img src="/assets/img/2017-10-20/paths.png" alt="Использование материализованных путей"></p>

<p>Рис. 6 Использование материализованных путей</p>

<p>Выборка поддерева по заданному узлу:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="n">path</span> <span class="k">LIKE</span> <span class="s1">'1.1%'</span> <span class="k">ORDER</span> <span class="k">BY</span> <span class="n">path</span>
</code></pre>
</div>

<p>Путь к узлу от корня:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">WHERE</span> <span class="s1">'1.1.3'</span> <span class="k">LIKE</span> <span class="n">path</span><span class="o">||</span><span class="s1">'%'</span> <span class="k">ORDER</span> <span class="k">BY</span> <span class="n">path</span>
</code></pre>
</div>

<p>Проверка, входит ли Cement в Construction Material/Fixtures:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="k">CASE</span> 
    <span class="k">WHEN</span> <span class="k">exists</span><span class="p">(</span><span class="k">SELECT</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">goods_category</span> <span class="k">AS</span> <span class="n">gc1</span><span class="p">,</span> <span class="n">goods_category</span> <span class="k">AS</span> <span class="n">gc2</span>
        <span class="k">WHERE</span> <span class="n">gc1</span><span class="p">.</span><span class="n">name</span> <span class="o">=</span> <span class="s1">'Construction Material/Fixtures'</span> 	
            <span class="k">AND</span> <span class="n">gc2</span><span class="p">.</span><span class="n">name</span> <span class="o">=</span> <span class="s1">'Cement'</span> 
            <span class="k">AND</span> <span class="n">gc2</span><span class="p">.</span><span class="n">path</span> <span class="k">LIKE</span> <span class="n">gc1</span><span class="p">.</span><span class="n">path</span><span class="o">||</span><span class="s1">'%'</span><span class="p">)</span>
    <span class="k">THEN</span> <span class="s1">'true'</span>
    <span class="k">ELSE</span> <span class="s1">'false'</span>
<span class="k">END</span>
</code></pre>
</div>

<p>В случае, если заранее известно максимальное количество уровней и максимальное число потомков на каждом уровне, можно обойтись без разделителей и использовать числовые коды с фиксированной разбивкой на группы разрядов. Пустые разряды заполняются нулями. Также возможно использование отдельных столбцов для каждого уровня иерархии (multiple lineage columns): при таком подходе пропадает необходимость использовать поиск по подстроке. Подобная схема применяется во многих классификациях, например, ОКАТО, NAICS.</p>

<p>К <strong><em>преимуществам</em></strong> метода материализованных путей можно отнести интуитивность представления данных и простоту типовых запросов.</p>

<p><strong><em>Недостатками</em></strong> метода являются сложные вставка нового узла дерева перемещение и удаление узла, избыточность хранения, сложность реализации поддержки целостности данных, неэффективные запросы, так как поиск выполняется по подстроке. Если материальные пути не используют разделители, а только числовые коды, то еще одним недостатком будет ограниченность количества уровней дерева.</p>

<h3 id="41-Модуль-ltree-в-postresql">4.1. Модуль ltree в PostreSQL</h3>

<p>В PostgreSQL есть специализированный модуль для работы с деревьями ltree, который позволяет использовать метод материализованных путей более эффективно и удобно. Этот модуль реализует тип данных ltree для представления меток данных label, хранящихся в иерархической древовидной структуре, и средства для поиска по дереву. Разрешенными символами для меток данных являются буквы, цифры и знак подчеркивания, максимальная длина одной метки должна быть меньше 256 байт (L1, 42, building_materials). Путь от корня до какой-либо метки хранится в виде последовательности меток, разделенных точкой (L1.L2.L3), максимальный путь в дереве должен быть меньше 65 Kb, рекомендованный размер максимального пути ~ 2 Kb. В документации утверждается, что на самом деле, это несущественное ограничение, и в качестве примера приводится максимальная длина DMOZ каталога (<a href="http://dmoztools.net/">http://dmoztools.net/</a>) - 240 байт. Для поиска можно использовать шаблоны двух типов: lquery (регулярное выражение для сопоставления значений ltree) и ltxtquery (полнотекстовый шаблон поиска по значениям ltree). Ключевое различие между lquery и ltxtquery заключается в том, что ltxtquery ищет слова без учета их позиции в пути метки.</p>

<p>Рассмотрим запросы к нашему дереву с ltree:</p>

<p>Установим плагин, создадим таблицу и заполним ее данными:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">CREATE</span> <span class="n">EXTENSION</span> <span class="nv">"ltree"</span><span class="p">;</span>

<span class="k">CREATE</span> <span class="k">TABLE</span> <span class="n">goods_category_ltree</span> <span class="p">(</span><span class="n">path</span> <span class="n">ltree</span><span class="p">,</span> <span class="n">name</span> <span class="n">text</span><span class="p">);</span>

<span class="k">INSERT</span> <span class="k">INTO</span> <span class="n">goods_category_ltree</span> <span class="p">(</span><span class="n">path</span><span class="p">,</span> <span class="n">name</span><span class="p">)</span> <span class="k">VALUES</span>
    <span class="p">(</span><span class="s1">'construction_materials'</span><span class="p">,</span> <span class="s1">'Construction Material/Fixtures'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.glass'</span><span class="p">,</span> <span class="s1">'Glass &amp; Facade'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.building_materials'</span><span class="p">,</span> <span class="s1">'Building Material'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.roofing'</span><span class="p">,</span> <span class="s1">'Roofing &amp; Cladding'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.glass.blocks'</span><span class="p">,</span> <span class="s1">'Blocks'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.glass.bricks'</span><span class="p">,</span> <span class="s1">'Bricks'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.glass.cement'</span><span class="p">,</span> <span class="s1">'Cement'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.building_materials.home_glazing'</span><span class="p">,</span> <span class="s1">'Home Glazing'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.roofing.metal_sheet'</span><span class="p">,</span> <span class="s1">'Metal Roofing Sheet'</span><span class="p">),</span>
    <span class="p">(</span><span class="s1">'construction_materials.roofing.pvc_sheet'</span><span class="p">,</span> <span class="s1">'PVC Roofing Sheet'</span><span class="p">);</span>
</code></pre>
</div>

<p>Выборка поддерева по заданному узлу:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">path</span> <span class="o">@&gt;</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">path</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">name</span> <span class="o">=</span> <span class="s1">'Blocks'</span><span class="p">);</span>
</code></pre>
</div>
<p>или</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="n">path</span><span class="p">,</span> <span class="n">name</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">path</span> <span class="o">~</span> <span class="s1">'construction_materials.glass.*'</span><span class="p">;</span>
</code></pre>
</div>

<p>Путь к узлу от корня:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="o">*</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">path</span> <span class="o">&lt;@</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">path</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">name</span> <span class="o">=</span> <span class="s1">'Construction Material/Fixtures'</span><span class="p">);</span>
</code></pre>
</div>

<p>Проверка, входит ли Cement в Construction Material/Fixtures:</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="k">CASE</span> <span class="k">WHEN</span> <span class="k">exists</span><span class="p">(</span><span class="k">SELECT</span> <span class="mi">1</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> 
    <span class="k">WHERE</span> <span class="p">(</span>
        <span class="k">SELECT</span> <span class="n">path</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">name</span> <span class="o">=</span> <span class="s1">'Construction material/ Fixtures'</span>
    <span class="p">)</span> <span class="o">@&gt;</span> <span class="p">(</span><span class="k">SELECT</span> <span class="n">path</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">name</span> <span class="o">=</span> <span class="s1">'Cement'</span><span class="p">))</span>
<span class="k">THEN</span> <span class="s1">'true'</span>
<span class="k">ELSE</span> <span class="s1">'false'</span>    
<span class="k">END</span>
</code></pre>
</div>

<p>Определить количество меток в пути (уровень)</p>
<div class="language-sql highlighter-rouge"><pre class="highlight"><code><span class="k">SELECT</span> <span class="n">path</span><span class="p">,</span> <span class="n">nlevel</span><span class="p">(</span><span class="n">path</span><span class="p">)</span> <span class="k">FROM</span> <span class="n">goods_category_ltree</span> <span class="k">WHERE</span> <span class="n">name</span> <span class="o">=</span><span class="s1">'Blocks'</span><span class="p">;</span>
</code></pre>
</div>

<h2 id="Заключение">Заключение</h2>
<p>Мы рассмотрели четыре популярных способа хранения древовидной структуры в реляционной базе данных. У каждого способа есть как свои достоинства, так и недостатки.</p>

<p>Из четырех методов только у списка смежности нет избыточности, нет необходимости в дополнительной поддержке целостности (кроме ссылочной); вставка и перемещение узлов дерева не затрагивают другие записи в таблице. Однако большинство типовых запросов для списка смежности используют рекурсию.</p>

<p>Для всех остальных рассмотренных способов рекурсия в запросах не требуется, но вставка и перемещение узлов не могут быть выполнены без обновления других, связанных с ними, узлов. Для способов хранения с помощью материализованных путей и вложенных множеств можно применить оптимизацию, хотя она и не убирает всех ограничений этих методов.</p>

<p>На следующих рисунках зеленым цветом условно обозначены данные, хранящиеся в реляционных таблицах, для рассмотренных способов представления иерархических структур.</p>

<table>
  <thead>
    <tr>
      <th><strong>Список смежности</strong></th>
      <th><strong>Подмножества</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="/assets/img/2017-10-20/intuitive-adjacency.png" alt="Списки смежности"></td>
      <td><img src="/assets/img/2017-10-20/intuitive-subsets.png" alt="Подмножества"></td>
    </tr>
  </tbody>
</table>

<table>
  <thead>
    <tr>
      <th><strong>Вложенные множества</strong></th>
      <th><strong>Материализованные пути</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="/assets/img/2017-10-20/intuitive-nested.png" alt="Вложенные множества"></td>
      <td><img src="/assets/img/2017-10-20/intuitive-paths.png" alt="Материализованные пути"></td>
    </tr>
  </tbody>
</table>

<p>Для списка смежности и материализованных путей хранимая структура соответствует изначальной структуре в предметной области. Для подмножеств структура усложняется наличием рефлексивных и транзитивных связей между потомками и предками. В случае вложенных множеств хранимые значения имеют весьма опосредованное отношение к изначальной структуре.</p>

<style type="text/css" class="trees-rdbms-comparison-pre">
.trees-rdbms-comparison-pre + table{
    border: 1px solid black;
    width: 720px;
}

.trees-rdbms-comparison-pre + table th, .trees-rdbms-comparison-pre + table td {
    border:1px solid black;
    padding: 0px 7px 3px;
}

</style>

<table>
  <thead>
    <tr>
      <th>&nbsp;</th>
      <th><strong>Список смежности</strong></th>
      <th><strong>Подмножества</strong></th>
      <th><strong>Вложенные множества</strong></th>
      <th><strong>Материализованные пути</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Влияние размера дерева на скорость поиска поддеревьев</strong></td>
      <td>сильное: каждый новый уровень вложенности - это +1 SELECT</td>
      <td>слабое</td>
      <td>слабое, можно добавить индексы на <code class="highlighter-rouge">left_key</code> и <code class="highlighter-rouge">right_key</code></td>
      <td>сильное (поиск по подстроке). Использование модуля ltree может ускорить операции так как поддерживает несколько типов индексов (B-дерево и GiST по значениям ltree)</td>
    </tr>
    <tr>
      <td><strong>Вставка узла</strong></td>
      <td>простая: не требует изменения других записей</td>
      <td>сложная: вставка нового узла в обе таблицы + добавление записей для каждого дочернего узла</td>
      <td>сложная: обновление всех узлов “правее и ниже”</td>
      <td>сложная: обновление всех дочерних узлов</td>
    </tr>
    <tr>
      <td><strong>Перемещение узла</strong></td>
      <td>простое: не требует изменения других записей</td>
      <td>сложная: обновление записей для предков и потомков узла</td>
      <td>сложная: обновление всех узлов “правее и ниже”</td>
      <td>сложная: обновление дочерних узлов и предков</td>
    </tr>
    <tr>
      <td><strong>Удаление узла</strong></td>
      <td>простое, каскадное</td>
      <td>простое, каскадное</td>
      <td>простое</td>
      <td>сложное, поиск по подстроке</td>
    </tr>
    <tr>
      <td><strong>Избыточность хранения</strong></td>
      <td>нет</td>
      <td>да</td>
      <td>да</td>
      <td>да</td>
    </tr>
    <tr>
      <td><strong>Поддержка целостности данных кроме ссылочной</strong></td>
      <td>не нужна</td>
      <td>нужна</td>
      <td>нужна</td>
      <td>нужна</td>
    </tr>
  </tbody>
</table>

<p><br></p>

  </div>
  
</article>