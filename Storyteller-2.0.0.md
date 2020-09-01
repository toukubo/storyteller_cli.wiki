# models

![model](https://p357.p1.n0.cdn.getcloudapp.com/items/6quebNxe/Image%202020-09-01%20at%2010.26.40%20PM.png?v=e47f5ef315a0f7b1a2e5c9febda023ac)

## General Development Flow

### Create Projects

以下は[airtable のGUIにて](https://airtable.com/tbl7v6WzaMTEIPUMN/viwHViQ1NQTU2lHIk?blocks=bippdj7RuF7Nsn7wu)にて実行

1. project name, github urlなどを設定する
2. core projectを作成する
3. 管理対象プロジェクト（実プロジェクト）を作成する

storytellerでは、storytellerによるコードジェンレーションしたコードを利用する（配置する）プロジェクトと、modelやsentence、attrやlayerといった「メタプログラミングに必要な、storytellerの実行に必要なプロジェクト」とがあります。後者はtarget_project_name_coreのような名称になることがおおいです。もしあなたがtwitterというプロジェクトをつくっていて、そのためのstoryteller coreプロジェクトが必要ならば、twitter_coreというプロジェクトも作ります。twitterというプロジェクト、twitter_coreというプロジェクトをつくりましょう。

the actual project that you wanna put the generated code 
管理対象プロジェクト＝core プロジェクト: storytellerのnouns(


in storyteller, we use the models, it's attrutes, features, use cases, scenarios, api specs, and code itself, are managed in the meta way. so those management contents are in the core project. so you have to make this too. 


## Noun やAttrの作成

//airtableの場合
1. airtbbleに実際のモデルのテーブル＋属性を作る
2. Nouns/Attrs テーブルを作る
3. noun/attr抽出コードを実行 -> nouns/attrsにtable名と属性名が抽出され、作成されます
4. nouns / attrs を storyteller development 用のairtableの[Nouns](https://airtable.com/tblEw1j4jfL4h4wSJ/viwB4srwJdEUOQ2j4?blocks=bippdj7RuF7Nsn7wu)と[Attrs](https://airtable.com/tbljY71uQZdXGAKBN/viwOBYACJTcABNsCG?blocks=bippdj7RuF7Nsn7wu)にコピペ！してください。





1. Project 画面にて frameworks を新規作成する
2. 作成したframeworkについて framework.from にbaseとなるframeworkを設定する
通常、rails,nodejs,graphql,といった大規模粒度のフレームワークから、api-mode-rails, restfull-rails,airtable-plusといったframeworkを選択します。storytellerにおいてはアプリケーションは個別に「framework」でありすべての個別のプロジェクト、ソフトウェアは「規約の集合体」を所有します。一般的なフレームワークの規約を拡張子、独自の規約を暗黙的に定義していますが、storytellerにおいてはこのframeworkの規約定義を明示的に所有することでその規約とコードにもとづき実装コード生成が行われます。（詳細は  Frameworksを参照）

## Framework Templatesの作成

1. システムが自動で、fromからfarmeworkと、framework.templatesをコピーして作成
2. fromした独自frameworkの独自templatesを実装する( verbing )

## create your own new framework for the thirdparty

e.g. some serivces like cloudsing ( an 3rd party service works which follow some basic conventions like restful )
例：cloudsign のような外部サービスであるが、一定の規約（RESTful）の場合

1. Creating a new framework. and name it 'cloudsign'. frameworkを新規作成し、"cloudsign"と命名.
2. Set 'from' with the 'restful api', on the cloudsign framework you made. 新規作成したcloudsign frameworkに対し、"from"にrestful を設定してください。
3. 

# framework

Frameworks has the similar strcturte, influeneced with Docker a lot, 
it can extends the templates layers using "from" based framework.
in storyteller, the framework is the collectoins of hte template layers. when a framework extneds another frameoworkg using from, similarily to the docker, the framework can use the Templates of the Framework. 
FrameworkはDockerに影響を受けた構造をもちます。








#### storyteller cli のinstall

```bash
npm install storyteller_cli -g
```

#### Config CLI

##### what happends internal of this 'init'

1. create .env file in the directory. Create one from the sample.env file.
2. it set the DEFAULTS from the backend settings. syncing form the stgoryteller backends.

most of the configurational variables in .env are for the project-wide configration, but some variables(e.g, layers) are for the configs. 

### Create and Set Project Frmeworks 




### Model Class Generationと Development Sentences

storytellerでは target projectにおける model classも、Base verbで生成します。
Base Verbはやや特殊な立ち位置のVerbで、おもに開発者の開発時Storyにて用いられます。（実行時、ユーザーやシステムがたどるSentences=Storyと区別して、開発時の実行手続き郡も「Sentences」に記述します。



```
sentence Developer Base Tweets -g 
```
frameworkがdao layerと「model」レイヤーなどを定義している



## General Optuons 
-g generation. If you run sentence, story command without -g option it just creates sentence and story to the backend ( or local data repo )
-f file. It create the generated files into the file/files. 
-p  placement ( templateのpathに基づき、target_project に配置します）

## storyteller command options
story tell -id=:id 
as defualt, storyteller tell takes Story file in the repository root.
you can specify the Storyfile path.
## sentence command options



# Story
It just contains the list of the sentence. storyteller cli calls "sentence" command to each of the sentences
``` Story
verb objecive secound_objective 
```
So it should go like
```
Users Post Tweets.
```


to the objective  ( and secound_objective ) , use nouns



## sentences 
sentence commands create sentences under the directory. 

```
cd core_project
sentence User Create Tweet -g
```


### Story for sentences
If you have Storyfile in the repository root
```
story tell -g



## Usage

### Single Sentence Usecase

```bash
sentence verb objecive secound_objective 
```
