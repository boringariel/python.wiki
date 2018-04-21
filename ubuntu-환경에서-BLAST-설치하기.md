PGL\blastp_seabone_clustermap 의 기능을 이용하기 위해서는 BLAST를 수행할 수 있어야 한다.<br>
그래서, BLAST를 이용하기 위한 ubuntu 환경에서의 설정을 알아보자.

- ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ <br>
여기서 blast를 다운로드할 주소를 복사한다.<br>
(NCBI - BLAST - BLAST download - BLAST+ executables - 인스톨러 다운로드 경로로 접속)
- ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.7.1+-x64-linux.tar.gz <br>
이 파일을 다운로드하기로 한다.<br>
(ncbi-blast-2.7.1+-x64-linux.tar.gz 파일)
- ubuntu bash를 연 뒤, 다운로드할 경로로 접속 후 명령어 입력

<pre><code>
$ wget ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ncbi-blast-2.7.1+-x64-linux.tar.gz
$ tar -xvzf ncbi-blast-2.7.1+-x64-linux.tar.gz
$ cd ncbi-blast-2.7.1+
$ cd bin
$ export PATH=$PATH:${PWD}
$ echo $PATH
</pre></code>

- 여기까지가 BLAST 설치 및 PATH 지정이다.<br>
제대로 설정되었다면 최상위 경로로 이동 `$cd `후 BLAST 작동을 확인해보자.

<pre><code>
$ blastp
BLAST query...
</pre></code>

위와 같은 결과가 나타난다면 정상적으로 설치된 것이다.