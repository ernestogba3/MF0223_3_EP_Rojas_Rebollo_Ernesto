# Ejercicio 2

## Comandos de linux
    1  ls
    2  tail -F /dev/null
    3  ls
    4  #!/bin/bash
    5  yes > /dev/null &
    6  cat /dev/zero | head -c 300M > /tmp/mem_test1 &
    7  cat /dev/zero | head -c 300M > /tmp/mem_test2 &
    8  mkdir -p /tmp/test_disk
    9  for i in {1..30}; do  dd if=/dev/zero of=/tmp/test_disk/file_$i bs=1M count=5; done
   10  mkdir dev_environment (PASO 1.1)
   11  ls
   12  cd dev_environment/ (PASO 1.2)
   13  ls
   14  mkdir frontend > public 
   15  ls
   16  rm -r public
   17  ls
   18  cd frontend 
   19  ls
   20  mkdir public
   21  ls
   22  mkdir src
   23  cd src
   24  mkdir components
   25  mkdir pages
   26  mkdir styles
   27  cd ..
   28  ls
   29  cd ..
   30  mkdir backend
   31  ls
   32  cd backend/
   33  mkdir app
   34  mkdir config
   35  mkdir tests
   36  cd ..
   37  ls
   38  mkdir database
   39  cd database/
   40  mkdir migrations
   41  cd ..
   42  mkdir docs
   43  mkdir scripts (Fin PASO 1.2)
   44  ls
   45  cd frontend/
   46  cd public/
   47  touch index.html (PASO 2.1)
   48  ls
   49  cd ..
   50  cd src
   51  touch app.js
   52  ls
   53  cd ls
   54  cd ..
   55  ls
   56  cd src
   57  ls
   58  cd styles/
   59  touch main.css (fin PASO 2.1)
   60  cd ..
   61  ls
   62  cd backend
   63  cd app
   64  touch server.js (PASO 2.2)
   65  cd ..
   66  ls
   67  cd ..
   68  cd scripts/
   69  touch deploy.sh (PASO 2.3)
   70  ls
   71  cd ..
   72  ls
   73  touch README.md (fin PASO 2.3)
   74  ls
   75  apt update (PASO 3.1)
   76  nano
   77  ls
   78  cd frontend
   79  ls
   80  cd public/
   81  ls
   82  nano index.html (PASO 3.2)
   83  cat index.html 
   84  cd ..
   85  cd backend
   86  ls
   87  cd app
   88  ls
   89  cd ..
   90  ls
   91  cd ..
   92  cd frontend/
   93  ls
   94  cd src
   95  ls
   96  nano app.js
   97  cat app.js
   98  cd ..
   99  ls
  100  cd src
  101  cd styles/
  102  c
  103  ls
  104  nano main.css
  105  cat main.css 
  106  cd ..
  107  pwd
  108  ls(PASO 4.1)
  109  ls -l -h
  110  ls -lha (PASO 4.2)
  111  pwd frontend/src/
  112  ls frontend/src/ (PASO 4.3)
  113  ls
  114  mkdir backup (PASO 5.1)
  115  cp -r frontend/ /backup (PASO 5.2)
  116  cd backend/
  117  ls
  118  cd app
  119  ls
  120  cp server.js /backup/server_backup.js (PASO 5.3)
  121  cd ..
  122  ls
  123  cd ..
  124  cd backup/
  125  ls
  126  ls -lha
  127  ls
  128  cd ..
  129  ls
  130  cd backup
  131  ls
  132  cd ..
  133  ls
  134  cd frontend
  135  ls
  136  cd src
  137  ls
  138  cd styles
  139  ls
  140  mv main.css /frontend/public 
  141  mv main.css frontend/public/ (PASO 6.1)
  142  ls
  143  mv main.css frontend/public
  144  ls -l
  145  mv main.css ../frontend/public
  146  mv main.css /dev_environment/frontend/public/
  147  ls
  148  cd ..
  149  cd backend/
  150  ls
  151  cd app
  152  ls
  153  cd ..
  154  cd frontend/
  155  ls
  156  cd src
  157  ls
  158  mv app.js App.js (PASO 6.2)
  159  ls
  160  mv App.js app.js
  161  ls
  162  cd ..
  163  ls
  164  cd ..
  165  cd backend
  166  ls
  167  cd config/
  168  ls
  169  ls -lha
  170  touch config.json
  171  ls
  172  mv config.json /dev_environment/backend/app/ (PASO 6.3)
  173  ls
  174  cd ..
  175  ls
  176  cd scripts/
  177  ls
  178  chmod +x deploy.sh (PASO 7.1)
  179  ls
  180  cd ..
  181  ls
  182  cd back
  183  cd backend/
  184  ls
  185  cd app
  186  ls
  187  chmod 640 server.js (PASO 7.2)
  188  ls
  189  cd ..
  190  ls
  191  chmod 444 README.md (PASO 7.3)
  192  ls -lha
  193  rm -rf frontend (PASO 8.1)
  194  ls
  195  cd back
  196  cd backup
  197  ls
  198  ls -lha
  199  cp -r frontend/ /backup (PASO 8.2)
  200  cd ..
  201  ls
  202  mkdir frontend
  203  ls
  204  cd frontend
  205  ls 
  206  mkdir public
  207  mkdir src
  208  cd src
  209  mkdir components
  210  mkdir pages
  211  mkdir styles
  212  touch App.js
  213  mv App.js app.js
  214  ls
  215  chmod +x app.js
  216  cd ..
  217  ls
  218  src
  219  ls
  220  cd src
  221  ls
  222  cd styles/
  223  touch main.css
  224  cd ..
  225  ls
  226  cd ..
  227  ls
  228  cd ..
  229  cp frontend/ /dev_environment/backup/
  230  cp -r frontend/ /dev_environment/backup/
  231  rm -rf frontend
  232  cp -r /dev_environment/backup/frontend/ /dev_environment/ 
  233  ls
  234  cd ..
  235  ls
  236  rm tmp
  237  rm /tmp
  238  ls -lha
  239  rm tmp
  240  cd tmp
  241  ls
  242  cd ..
  243  rm -r tmp (PASO 9.1)
  244  ls
  245  cd dev_environment/
  246  ls
  247  cd backup/
  248  ls
  249  cd ..
  250  ls
  251  cd backend
  252  ls
  253  cd app
  254  ls
  255  cp server.js /dev_environment/backup/server_backup.js
  256  cd ..
  257  ls
  258  cd backup/
  259  ls
  260  rm server_backup.js (PASO 9.2)
  261  cd ..
  262  ls
  263  tree
  264  apt install tree
  265  sudo apt install tree
  266  apt install sudo
  267  ls
  268  ls -tree
  269  ls -help
  270  ls --help
  271  ls -a
  272  ls -g
  273  ls -all
  274  ls -R (PASO 9.3)
  275  pwd (PASO 9.4)
  276  history (PASO 9.5)
  277  touch historial.txt > history
  278  nano historial.txt
  279  history > historial.txt 
