# Xhell 演示示例

这是一个完整的 Xhell 使用演示脚本，展示所有功能。

## 演示场景 1：基础命令操作

```bash
# 启动 Xhell
./xhell

# 显示帮助
xhelp

# 显示当前目录
xpwd

# 列出当前目录文件
xls

# 切换到 /tmp 目录
xcd /tmp

# 确认目录切换
xpwd

# 回到主目录
xcd

# 确认回到主目录
xpwd

# 使用 - 返回上一目录
xcd -

# 再次确认
xpwd
```

## 演示场景 2：文件创建和内容操作

```bash
# 创建一个新文件
xtouch demo.txt

# 向文件写入内容（覆盖）
xecho "Hello, this is Xhell!" > demo.txt

# 查看文件内容
xcat demo.txt

# 追加内容到文件
xecho "This is the second line" >> demo.txt

# 再次查看文件
xcat demo.txt

# 复制文件
xcp demo.txt demo_backup.txt

# 列出文件，确认复制成功
xls
```

## 演示场景 3：目录操作

```bash
# 使用系统命令创建目录
mkdir test_folder

# 进入目录
xcd test_folder

# 创建多个文件
xtouch file1.txt
xtouch file2.txt
xtouch file3.txt

# 列出目录内容
xls

# 返回上级目录
xcd ..

# 递归复制目录
xcp -r test_folder test_folder_copy

# 列出文件，确认目录被复制
xls
```

## 演示场景 4：重定向功能

```bash
# 标准输出重定向（覆盖）
xecho "First line" > output.txt

# 查看文件
xcat output.txt

# 标准输出重定向（追加）
xecho "Second line" >> output.txt
xecho "Third line" >> output.txt

# 查看完整文件
xcat output.txt

# 将目录列表保存到文件
xls > filelist.txt
xcat filelist.txt

# 错误重定向示例（故意访问不存在的文件）
xcat nonexistent_file.txt 2> error.log

# 查看错误日志
xcat error.log
```

## 演示场景 5：管道命令

```bash
# 创建测试文件
xecho "apple" > fruits.txt
xecho "banana" >> fruits.txt
xecho "cherry" >> fruits.txt
xecho "apricot" >> fruits.txt

# 使用管道过滤
xcat fruits.txt | grep ap

# 系统命令管道示例
ps -ef | grep bash

# 统计行数
xcat fruits.txt | wc -l

# 列出文件并过滤
xls | grep txt
```

## 演示场景 6：组合使用

```bash
# 管道 + 重定向
xcat fruits.txt | grep ap > filtered.txt
xcat filtered.txt

# 复杂管道
ps aux | grep root | wc -l

# 多个命令组合
xls > all_files.txt
xcat all_files.txt | grep txt > txt_files.txt
xcat txt_files.txt
```

## 演示场景 7：文件和目录删除

```bash
# 删除单个文件
xrm demo_backup.txt

# 确认删除
xls

# 删除目录（需要 -r 选项）
xrm -r test_folder_copy

# 确认删除
xls
```

## 演示场景 8：移动和重命名

```bash
# 重命名文件
xmv demo.txt renamed_demo.txt

# 确认重命名
xls

# 移动文件到目录
xmv renamed_demo.txt test_folder/

# 确认移动
xls
xls test_folder
```

## 演示场景 9：外部命令调用

```bash
# 使用 Linux 系统命令
ls -la

# 查看进程
ps aux | head -10

# 查看系统信息
uname -a

# 查看当前用户
whoami

# 查看日期时间
date

# 查看磁盘使用情况
df -h

# 查看文件内容（系统命令）
cat /etc/passwd | head -5
```

## 演示场景 10：历史和日志

```bash
# 查看命令历史
xhistory

# 查看执行日志（彩色显示）
xjournalctl
```

## 演示场景 11：xtee 命令

```bash
# 从标准输入读取并同时输出到文件和屏幕
# 注意：xtee 需要从标准输入读取，这里演示如何使用
xecho "test data" | xtee tee_output.txt

# 查看输出文件
xcat tee_output.txt
```

## 演示场景 12：错误处理

```bash
# 不存在的命令
notexistcommand

# 不存在的文件
xcat nonexistent.txt

# 缺少参数
xcp

# 权限问题（如果有的话）
xcat /root/secret_file 2> permission_error.log
xcat permission_error.log

# 目录删除不用 -r
mkdir temp_dir
xrm temp_dir
# 应该报错，然后正确使用：
xrm -r temp_dir
```

## 演示场景 13：清理

```bash
# 清理所有测试文件
xrm output.txt
xrm filelist.txt
xrm error.log
xrm filtered.txt
xrm all_files.txt
xrm txt_files.txt
xrm fruits.txt
xrm tee_output.txt
xrm -r test_folder

# 确认清理完成
xls

# 退出 Xhell
quit
```

## 完整演示脚本（一键运行）

保存以下内容为 `demo.sh`：

```bash
#!/bin/bash

echo "=== Xhell 自动演示 ==="
echo ""

# 启动 Xhell 并执行一系列命令
{
    echo "xhelp"
    sleep 1
    echo "xpwd"
    sleep 1
    echo "xls"
    sleep 1
    echo "xtouch test.txt"
    sleep 1
    echo "xecho 'Hello Xhell' > test.txt"
    sleep 1
    echo "xcat test.txt"
    sleep 1
    echo "xcp test.txt test2.txt"
    sleep 1
    echo "xls | grep test"
    sleep 1
    echo "xhistory"
    sleep 1
    echo "xjournalctl"
    sleep 1
    echo "xrm test.txt test2.txt"
    sleep 1
    echo "quit"
} | ./xhell

echo ""
echo "=== 演示完成 ==="
```

运行演示：
```bash
chmod +x demo.sh
./demo.sh
```

## 性能测试

测试 Xhell 处理大量文件的能力：

```bash
# 创建测试目录
mkdir benchmark
xcd benchmark

# 创建100个文件
for i in {1..100}; do xtouch file_$i.txt; done

# 列出所有文件
xls

# 批量操作
for i in {1..100}; do xecho "Content $i" > file_$i.txt; done

# 统计文件数量
xls | wc -l

# 清理
xcd ..
xrm -r benchmark
```

## 高级技巧

### 技巧 1：使用管道过滤日志

```bash
# 查看成功的命令
cat ~/.xhell_journal.log | grep SUCCESS

# 查看失败的命令
cat ~/.xhell_journal.log | grep FAILED

# 查看最近的10条日志
tail -10 ~/.xhell_journal.log
```

### 技巧 2：组合系统命令

```bash
# 查找大文件
find . -type f -size +1M

# 统计代码行数
find src -name "*.c" -exec wc -l {} \; | awk '{sum+=$1} END {print sum}'

# 监控进程
ps aux | grep xhell
```

### 技巧 3：批处理

```bash
# 批量创建和处理文件
for i in {1..10}; do
    xtouch batch_$i.txt
    xecho "Batch file $i" > batch_$i.txt
done

# 批量查看
for i in {1..10}; do
    xcat batch_$i.txt
done

# 批量删除
for i in {1..10}; do
    xrm batch_$i.txt
done
```

## 注意事项

1. **管道限制**：目前只支持单级管道（cmd1 | cmd2）
2. **引号处理**：命令参数中的引号会被处理，但复杂的引号嵌套可能不支持
3. **后台运行**：暂不支持 & 后台运行
4. **通配符**：需要依赖 shell 展开，Xhell 本身不处理 * 等通配符
5. **环境变量**：可以使用 $PATH 等环境变量（由系统提供）

## 故障排除

如果遇到问题，可以：

1. 查看日志：`cat ~/.xhell_journal.log`
2. 查看历史：`cat ~/.xhell_history`
3. 重新编译：`make clean && make`
4. 检查权限：`chmod +x xhell`

祝你使用愉快！

