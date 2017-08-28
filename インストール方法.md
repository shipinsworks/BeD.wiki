Xilinx Vivadoが必要です。GUIでのインストールは情報がたくさんありますので、省略します。
CUIでは、とても大きなインストールアーカイブをダウンロードする必要がありますので注意してください。
しかし、インストール自体は問題なくできます。

後は、BeDの環境をcloneして、環境変数を設定する必要があります。

    $ git clone https://github.com/shipinsworks/BeD.git BeD
    $ cd BeD
    $ export BED_INSDIR=$(pwd)
    $ export XV_PATH=/opt/Xilinx/Vivda/2017.2
    $ export PATH=${XV_PATH}/bin:${BED_INSDIR}/bed/bin:${PATH}

以上で完了です。