# Working with directories

```
$   pwd
/home/username/tutorial_folder
```
<br/>


```
$   mkdir subfolder_{1..3} "subfolder_1/new folder"
```
<br/>


```
$   cd subfolder_1
```
<br/>


```
$   cd ..
```
<br/>


```
$   ls
subfolder_1 subfolder_2 subfolder_3
```
<br/>


```
$   touch subfolder_3/dummy_file_{a..c}
$   ls -l -h subfolder_3
-rw-r--r-- 1 username username 0 Oct 22 21:54 dummy_file_a                                                         
-rw-r--r-- 1 username username 0 Oct 22 21:54 dummy_file_b                                                         
-rw-r--r-- 1 username username 0 Oct 22 21:54 dummy_file_c
```
<br/>


```
$   rm -d subfolder_2
```
<br/>


```
$   rm -r subfolder_3
$   ls
subfolder_1
```
<br/>


```
$   cp -r subfolder_1 subfolder_1_copy
$   ls
subfolder_1 subfolder_1_copy
```
<br/>


```
$   mv subfolder_1_copy subfolder_1
$   ls subfolder_1
subfolder_1_copy
```
<br/>


# Working with files

```
$   wget -O sample_data \
>   