1.1 입출력(I/O)과 스트림(Stream)

▶ 입출력(I/O)이란?
 - 입력(Iuput)과 출력(Output)을 줄여 부르는 말
 - 두 대상 간의 데이터를 주고 받는 것
 - 흐름의 방향(입력 스트림(InputStream), 출력 스트림(OutputStream))과 
   데이터의 형태(문자 스트림, 바이트 스트림)에 따라 나뉜다.

▶ 스트림(Stream)이란?
 - 데이터를 운반(입출력)하는데 사용되는 연결통로
 - 데이터의 흐름(근원지[Data Source], 목적지[Data Destination])
 - 입출력을 동시에 하려면 2개의 스트림이 필요하다.
   
   (1) 특징 
      1. FIFO (First in First out)
      2. 지연성
      3. 유연성
      4. 단방향성 (스트림 2개 필요)
 
   (2) 역할
      1. 근본 : 근원지, 목적지와 직접 연결된 스트림
      2. 브릿지 (byte형 문자가 깨질수도 있기 때문에): byte Stream -> char Stream
      ( InputStreamReader, OutputStreamWriter )
      3. 응용(목적, 필터) : 목적
     
    # 사용법
    ## InputStream is = System.in; 
    // is : 노드, 근본
    ##Reader ir = new InputStreamReader(is); 
    // ir : 브릿지
    ## BufferedReader br = new BufferedReader(ir); 
    // 응용, 목적, 필터
    ##String line = br.readLine();
    // 한 줄을 다 읽음
    ##PrintStream ps = System.out; 
    // ps : 근본, 노드
    ps.println(line);
   
1.2 바이트 스트림(Byte Stream)과 문자 스트림(Character Stream)

▶ 바이트 스트림(Byte Stream)
 - 1바이트 스트림이다.
 - 데이터를 바이트(byte)단위로 주고 받는다.
 ex) XXXInputStream, XXXOutputStream

▶ 문자 스트림(Character Stream)
 - 2바이트 스트림이다.
 ex) XXXReader, XXXWriter 
 
| 생성자                            | 설명                                                                                                     |
|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| File(File parent, String child)   | 이미 생성되어 있는 File 객체(parent)와 그 디렉터리의 하위 디렉터리 이름으로 새로운 File 객체를 생성한다. |
| File(String pathname)             | 지정한 디렉터리 이름으로 File 객체를 생성한다.                                                           |
| File(String parent, String child) | 상위 디렉터리(parent)와 하위 디렉터리(child)로 File 객체를 생성한다.                                     |
| File(URI uri)                     | URI에 따른 File 객체를 생성한다.                                                                         |

