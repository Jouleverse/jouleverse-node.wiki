# 本文档适用于机器上有备份与云文档登记或节点信息一致信息的nodekey文件，但当前运行nodekey与云文档不相符的情况

# cat等于查看，cat nodekey的内容时，显示的内容一定要保密
示例：

cat /home/lighthouse/data/mainnet.old/geth/nodekey

9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxyyyyroot@VM-8-2-ubuntu:/home/lighthouse#，其中9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxyyyy一定要保密

# 正文

1、查看当前节点信息：

lighthouse@VM-8-2-ubuntu:~$```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

'>'```admin.nodeInfo```

'>'```exit```  ///退出geth

2、进入管理员模式

lighthouse@VM-8-2-ubuntu:~$```suto -s```

3、查找叫nodekey的文件，示例：

root@VM-8-2-ubuntu:/home/lighthouse#```find / -name "nodekey" 2>/dev/null```

/home/lighthouse/data/nodekey

/home/lighthouse/data/mainnet/geth/nodekey

/home/lighthouse/data/mainnet.old/mainnet/geth/nodekey

/home/lighthouse/data/mainnet.old/geth/nodekey

4、查看nodekey的文件与当前运行节点文件的差异，示例：

root@VM-8-2-ubuntu:/home/lighthouse#```cat /home/lighthouse/data/nodekey```

3xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxttttroot@VM-8-2-ubuntu:/home/lighthouse# 

root@VM-8-2-ubuntu:/home/lighthouse#```cat /home/lighthouse/data/mainnet/geth/nodekey```   //当前节点nodekey文件路径

3xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxttttroot@VM-8-2-ubuntu:/home/lighthouse#    //当前节点nodekey文件内容

root@VM-8-2-ubuntu:/home/lighthouse#```cat /home/lighthouse/data/mainnet.old/mainnet/geth/nodekey```

9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxyyyyroot@VM-8-2-ubuntu:/home/lighthouse# 

root@VM-8-2-ubuntu:/home/lighthouse#```cat /home/lighthouse/data/mainnet.old/geth/nodekey```   //先前节点nodekey文件路径

9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxyyyyroot@VM-8-2-ubuntu:/home/lighthouse#    //先前节点nodekey文件内容

5、复制先前nodekey文件到当前节点文件夹，示例：

root@VM-8-2-ubuntu:/home/lighthouse# ```cp /home/lighthouse/data/mainnet.old/geth/nodekey /home/lighthouse/data/mainnet/geth/nodekey```

6、查看复制后的当前nodekey文件内容，示例：

root@VM-8-2-ubuntu:/home/lighthouse#```cat /home/lighthouse/data/mainnet/geth/nodekey```

9xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxyyyyroot@VM-8-2-ubuntu:/home/lighthouse#

7、查看当前节点信息

root@VM-8-2-ubuntu:/home/lighthouse#```exit```

exit

lighthouse@VM-8-2-ubuntu:~$```sudo docker exec -it jouleverse-mainnet /j/geth attach /data/mainnet/geth.ipc```

显示节点信息

'>'```admin.nodeInfo```

显示节点信息

出现节点信息与云文档登记信息核对

'>'```exit```  ///退出geth
