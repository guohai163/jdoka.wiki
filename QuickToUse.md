## 参数配置
### 不带参数的SQL配置指导
1. 打开 conf/profession.conf 文件
    ~~~ ini
    # 方括号内为你要用的业务名，也是需求方要发的邮件标题
    [昨日注册人数]
    # 查询脚本
    sql = SELECT count(*) as yday_reg_num  FROM [community_login_log] WHERE DateDiff(dd,login_time,getdate())=1
    # 要使用的DB，会去db-config.ini进行搜索
    database = accountdb-log
    # 自定义参数，白名单。只有白名单内用户发信才进行查询。如无该字段不限制发件人
    whitelist = xxx@gmail.com
    ~~~
2. 打开 conf/db-config.ini 看一下上步操作时使用的DB在本文件是否有，如果不存在需要新建一个节点
    ~~~ ini
    # 方括号内要与上一步一致
    [accountdb-log]
    # 服务器IP
    server = 10.0.0.1
    user = <user>
    password = xxxxxxxxxx
    # 数据库类型，目前支持 mssql或mysql
    drive = mssql
    ~~~
3. 提交合并到release分支，测试邮件，注意邮件标题要在第一步配置的方括号内的一致。并在前面接  [q]
    ![mail](https://raw.githubusercontent.com/wiki/guohai163/jdoka/img/mail2result.png)

### 邮件内需要带参数的使用方法
1. 打开 conf/profession.conf 文件
~~~ ini
# 与第一种配置方式基本一致，只是不需要sql字段，增加funname字段
[身份证查询]
# 反射的方法名
funname = idcard_query
# 要使用的DB，会去db-config.ini进行搜索
database = accountdb
# 自定义参数，白名单
whitelist = xxx@gmail.com
~~~
2. 检查 conf/db-config.ini 文件 
3. 打开sqlscript.py。在文件结尾追加一个新的方法
~~~ python
# 方法名，同第一步funname字段内的值。
def idcard_query(profession_config, parm):
    """
    身份证查询
    :param profession_config: profession配置文件，
    :param parm: 用邮件内容组成的参数，主要使用parm['body']为邮件内容
    :return:
    """
    LOG.debug('准备查询身份证')
    # 处理查询数据
    accounts = re.search(r'account:([^\r\n]+)', parm['body'], re.M | re.I).group(1).split(',')
    LOG.debug('待查询账号:%s', accounts)
    # 查询成功，生成SQL语句
    if len(accounts) == 0:
        LOG.debug('解析错误，未进行数据查询')
        return None
    else:
        # 按多条in进行查询准备SQL
        sql = """select a.account,b.cer_number,[nickname] from [userid_account_rel] a
                        inner join [game_person_detail] b on a.user_id=b.user_id
                        where a.account in ('%s')""" % '\',\''.join(accounts)
        LOG.debug(sql)
    return sql
~~~
3. 提交合并到release分支，测试邮件，注意邮件标题要在第一步配置的方括号内的一致。并在前面接  [q]
~~~ txt
邮件标题：[q]身份证查询
邮件正文：

account:test001,test002,test003
~~~

## 本地测试

本地建议使用docker环境进行测试。

~~~ base
docker run --rm -v /home/jdoka/conf/:/opt/jdoka/conf/ -v /home/jdoka/sqlscript.py:/opt/jdoka/sqlscript.py gcontainer/jdoka:1.0
~~~