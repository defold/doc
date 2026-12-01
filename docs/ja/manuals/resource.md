---
title: Defold のリソース管理
brief: このマニュアルでは、Defold がリソースを自動的に管理する仕組みと、メモリ占有量やバンドルサイズの制約を守るためにリソースの読み込みを手動で管理する方法を説明します。
---

# リソース管理 {#resource-management}

非常に小さなゲームを制作する場合、対象プラットフォームの制限（メモリ占有量、バンドル（bundle）のサイズ、処理能力、バッテリー消費）が問題になることは一度もないかもしれません。しかし、より大きなゲームを制作する場合、特に携帯デバイスでは、メモリ消費量が最大の制約の1つになる可能性が高いです。経験豊富なチームは、プラットフォームの制約に合わせて、リソース（resource）の使用量の上限を慎重に定めます。Defold には、メモリとバンドルサイズの管理に役立つさまざまな機能があります。このマニュアルでは、これらの機能の概要を説明します。

## 静的なリソースツリー {#the-static-resource-tree}

Defold でゲームをビルドするときは、リソースツリー（resource tree）を静的に宣言します。ゲームのすべての部分は、起動時に読み込まれるブートストラップコレクション（bootstrap collection、通常は「main.collection」）を起点とするツリーに結び付けられます。リソースツリーはすべての参照をたどり、それらの参照に関連するすべてのリソースを含みます。

- ゲームオブジェクト（game object）とコンポーネント（component）のデータ（アトラス、サウンドなど）。
- ファクトリー（factory）コンポーネントのプロトタイプ（prototype）。対象はゲームオブジェクトとコレクション（collection）です。
- コレクションプロキシ（collection proxy）コンポーネントの参照先（コレクション）。
- *game.project* で宣言した[カスタムリソース（custom resource）](/manuals/project-settings/#custom-resources)。

![リソースツリー](images/resource/resource_tree.png)

::: sidenote
Defold には、[バンドルリソース（bundle resource）](/manuals/project-settings/#bundle-resources)という概念もあります。バンドルリソースはアプリケーションバンドルに含まれますが、リソースツリーには含まれません。バンドルリソースには、プラットフォーム固有の補助ファイルから、[ファイルシステムから読み込んで](/manuals/file-access/#how-to-access-files-bundled-with-the-application)ゲームで使用する外部ファイル（たとえば FMOD のサウンドバンク）まで、あらゆるファイルを使用できます。
:::

ゲームの *バンドルを作成する* ときは、リソースツリー内のものだけが含まれます。ツリー内で参照されていないものはすべて除外されます。バンドルに含めるものと除外するものを手動で選択する必要はありません。

ゲームを *実行する* と、エンジンはツリーの起点であるブートストラップから、次のリソースをメモリに読み込みます。

- 参照されているすべてのコレクションとその内容。
- ゲームオブジェクトとコンポーネントのデータ。
- ファクトリーコンポーネントのプロトタイプ（ゲームオブジェクトとコレクション）。

ただし、次の種類の参照先リソースは、実行時にエンジンによって自動的に読み込まれません。

- コレクションプロキシを介して参照されるゲームワールド（game world）のコレクション。ゲームワールドは比較的大きいため、コードから手動で読み込みとアンロードを開始する必要があります。詳細は[コレクションプロキシのマニュアル](/manuals/collection-proxy)を参照してください。
- *game.project* の *Custom Resources* 設定で追加したファイル。これらのファイルは、[`sys.load_resource()`](/ref/sys/#sys.load_resource) 関数を使用して手動で読み込みます。

Defold の標準的なリソースのバンドル作成と読み込みの動作を変更すると、リソースをメモリに読み込む方法とタイミングを細かく制御できます。

![リソースの読み込み](images/resource/loading.png)

## ファクトリーのリソースの動的な読み込み {#dynamically-loading-factory-resources}

ファクトリーコンポーネントが参照するリソースは、通常、そのコンポーネントの読み込み時にメモリに読み込まれます。これにより、ランタイムにファクトリーが存在するとすぐに、それらのリソースをゲーム内に生成できる状態になります。この標準動作を変更してファクトリーのリソースの読み込みを遅らせるには、ファクトリーの *Load Dynamically* チェックボックスをオンにするだけです。

![動的な読み込み](images/resource/load_dynamically.png)

このチェックボックスをオンにすると、参照先のリソースは引き続きゲームのバンドルに含まれますが、エンジンはファクトリーのリソースを自動的には読み込みません。代わりに、次の2つの方法を使用できます。

1. オブジェクトを生成したいときに、[`factory.create()`](/ref/factory/#factory.create) または [`collectionfactory.create()`](/ref/collectionfactory/#collectionfactory.create) を呼び出します。これにより、リソースが同期的に読み込まれてから、新しいインスタンスが生成されます。
2. [`factory.load()`](/ref/factory/#factory.load) または [`collectionfactory.load()`](/ref/collectionfactory/#collectionfactory.load) を呼び出して、リソースを非同期的に読み込みます。リソースが生成可能な状態になると、コールバックが呼び出されます。

この仕組みの詳細は、[ファクトリーのマニュアル](/manuals/factory)と[コレクションファクトリー（collection factory）のマニュアル](/manuals/collection-factory)を参照してください。

## 動的に読み込んだリソースのアンロード {#unloading-dynamically-loaded-resources}

Defold は、すべてのリソースの参照カウントを保持しています。あるリソースのカウントがゼロになった場合、そのリソースを参照しているものがなくなったことを意味します。そのリソースはメモリから自動的にアンロードされます。たとえば、ファクトリーで生成したすべてのオブジェクトを削除し、さらにファクトリーコンポーネントを持つオブジェクトも削除すると、それまでファクトリーが参照していたリソースがメモリからアンロードされます。

*Load Dynamically* をオンにしたファクトリーでは、[`factory.unload()`](/ref/factory/#factory.unload) または [`collectionfactory.unload()`](/ref/collectionfactory/#collectionfactory.unload) 関数を呼び出せます。この呼び出しにより、ファクトリーコンポーネントからそのリソースへの参照が削除されます。そのリソースをほかに参照しているものがなければ（たとえば、生成したすべてのオブジェクトを削除していれば）、リソースはメモリからアンロードされます。

## バンドルからのリソースの除外 {#excluding-resources-from-bundle}

[Live Update パッケージ](/manuals/archive-manifest/)を使うと、アプリケーションとは別にリソースを配信できます。たとえば、追加のレベルを名前付きパッケージに置いて HTML5 の初回ダウンロードを小さくし、対応するパッケージをマウントしてからそのコレクションプロキシをロードできます。[従来の方式](/manuals/live-update/#legacy-live-update-settings)ではプロキシの *Exclude* プロパティでコンテンツを選択します。
