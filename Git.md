# **Git疑難雜症**

[TOC]

# 為什麼.dll .exe都沒辦法追蹤

因為git預設去找了一個全局的忽略檔，它的位置可能會是在 `/USER/<USER_NAME>/.gitignore_global`

把他找出來編輯一下。



# github 無法辨識TOC目錄標籤怎麼辦呢?

 TOC - Table of Content   目錄

 https://learnku.com/laravel/t/106/github-toc-chrome-plugin-for-github-readme-and-wiki-articles-plus-directories 

用Chrome裝Github Toc插件吧

# smart git在ubuntu上安裝

```shell
sudo add-apt-repository ppa:eugenesan/ppa
sudo apt-get update
sudo apt-get install smartgit
smartgit
```



java 8 

```shell
sudo apt update
sudo apt install openjdk-8-jdk openjdk-8-jre
```

```shell
# code /etc/environment
JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/"
JRE_HOME="/usr/lib/jvm/java-8-openjdk-amd64/jre"
```

```shell
reboot
```





# [Home](./Home)

