Edit file .bashrc:
# gedit ~/.bashrc
umcomment #force_color_prompt=yes
edit "PS1="${debian_chroot:+($debian_chroot)}\[\033[01;36m\]\u@\h\[\033[00m\]:\[\033[01;31m\]\w\[\033[00m\]\$" " => "PS1="${debian_chroot:+($debian_chroot)}\[\033[01;36m\]\u\[\033[00;32m\]@\h\[\033[00m\]:\[\033[01;31m\]\w\[\033[00;36m\]\$(parse_git_branch)\[\033[00m\]\$ " "
save file
Further reference: https://ubuntugenius.wordpress.com/2011/07/11/how-to-change-the-command-line-prompt-colour-in-the-ubuntulinux-terminal/