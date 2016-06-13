<h3>Chú ý:</h3>
Khi push giữ liệu lên xuất hiện lỗi sau<br/>
<strong>C:\xampp\htdocs\sango.com> git.exe push --porcelain --progress --recurse-submodules=check origin refs/heads/master:refs/heads/master
'master' rejected (non-fast-forward)
error: failed to push some refs to 'git@github.com:ngocphan1995/sango.com.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
Not all refs have been pushed.
</strong><br/>
Cần sử dụng câu lệnh git sau để push dữ liệu:<strong>"git push -f origin master"</strong>
