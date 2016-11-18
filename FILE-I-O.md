#1.1 입출력(I/O)과 스트림(Stream)

##▶ 입출력(I/O)이란?
 - 입력(Iuput)과 출력(Output)을 줄여 부르는 말
 - 두 대상 간의 데이터를 주고 받는 것
 - 흐름의 방향(입력 스트림(InputStream), 출력 스트림(OutputStream))과 
   데이터의 형태(문자 스트림, 바이트 스트림)에 따라 나뉜다.

##▶ 스트림(Stream)이란?
 - 데이터를 운반(입출력)하는데 사용되는 연결통로
 - 데이터의 흐름(근원지[Data Source], 목적지[Data Destination])
 - 입출력을 동시에 하려면 2개의 스트림이 필요하다.
 - 키보드 ----> 운영체제 ----> 프로그램 ( --> Stream)
   
###  (1) 특징 
      1. FIFO (First in First out)
      2. 지연성
      3. 유연성
      4. 단방향성 (스트림 2개 필요)
 
###  (2) 역할
      1. 근본 : 근원지, 목적지와 직접 연결된 스트림
      2. 브릿지 (byte형 문자가 깨질수도 있기 때문에): byte Stream -> char Stream
      ( InputStreamReader, OutputStreamWriter )
      3. 응용(목적, 필터) : 목적
     
    사용법
    InputStream is = System.in; 
    -> is : 노드, 근본
    Reader ir = new InputStreamReader(is); 
    -> ir : 브릿지
    BufferedReader br = new BufferedReader(ir); 
    -> 응용, 목적, 필터
    String line = br.readLine();
    -> 한 줄을 다 읽음
    PrintStream ps = System.out; 
    -> ps : 근본, 노드
    ps.println(line);
   


```java
import java.io.*;

class Fileio{
	InputStream is = System.in; // is : 근본
    InputStreamReader isr = new InputStreamReader(is); // isr : 브릿지
    BufferedReader br = new BufferedReader(isr); // br : 필터
    Reader r = isr;
    
    FileWriter fw; // fw : 근본
    Writer w;
    PrintWriter pw; // pw : 필터
    FileReader fr; // fr : 근본
    BufferedReader brFile; // brFile : 필터
    
    Fileio(){
		try{
        	fw = new FileWriter("result.txt");
            w = fw;
		}catch(IOException ie){
		}
	}
    
    void m1(){		// 키보드 -> 파일 (Reader,Writer)
		char cs[] = new char[128];
        try{
        	int i = 0;
            while((i == r.read(cs))!= -1){
            	w.write(cs,0,i);
                w.flush();
			}
        }catch(IOException ie){
        }
    }
    
    void m2(){		//키보드 -> 파일 (InputStreamReader, FileWriter)
		char cs[] = new char[128];
        try{
        	int i = 0;
            while((i = isr.read(cs)) != -1){
            	fw.write(cs, 0, i);
                fw.flush();
            }
        }catch(IOException ie){
        }
    }
    
    void m3(){			// 키보드 -> 파일 (BufferedReader -> PrintWriter)
		pw = new PrintWriter(w, true);
        String line = "";
        try{
        	while((line = br.readLine()) != null){
            	pw.println(line);
            }
        }catch(IOException ie){
       	}
    }
    
    void m4(){				// 파일 (B.java) -> 파일 (Bcopy.java) [BufferedReader, PrintWriter]
		try{
        	fr = new FileReader("B.java");
            brFile = new BufferedReader(fr);
        }catch(FileNotFoundException fnfe){
        }
        
        pw = new PrintWriter(w, true);
        String line = "";
        try{
        	while((line = brFile.readLine()) != null){
            	pw.println(line);
            }
            System.out.println("복사성공");
        }catch(IOException ie){
        }
    }
    public static void main(String[] args)
    {
    	Fileio fi = new Fileio();
        
        fi.m1();
        fi.m2();
        fi.m3();
        fi.m4();
    }
}
```
#1.2 바이트 스트림(Byte Stream)과 문자 스트림(Character Stream)

## 바이트 스트림(Byte Stream)
 - 1바이트 스트림이다.
 - 데이터를 바이트(byte)단위로 주고 받는다.
 ex) XXXInputStream, XXXOutputStream

## 문자 스트림(Character Stream)
 - 2바이트 스트림이다.
 ex) XXXReader, XXXWriter 
 

#1.3 자바의 File과 Files 클래스
-> 파일만 가리키는 것이 아니고 디렉터리 정보도 포함한다.
- 존재하는지 
- 파일인지 디렉터리인지,
- 읽거나, 쓰거나, 실행할 수 있는지
- 언제 수정되었는지
 를 확인하는 기능과 해당 파일의
- 이름을 바꾸고,
- 삭제하고,
- 생성하고,
- 전체 디렉터리를 확인하는 등의 기능을 제공한다.

| 생성자                            | 설명                                                                                                     |
|-----------------------------------|----------------------------------------------------------------------------------------------------------|
| File(File parent, String child)   | 이미 생성되어 있는 File 객체(parent)와 그 디렉터리의 하위 디렉터리 이름으로 새로운 File 객체를 생성한다. |
| File(String pathname)             | 지정한 디렉터리 이름으로 File 객체를 생성한다.                                                           |
| File(String parent, String child) | 상위 디렉터리(parent)와 하위 디렉터리(child)로 File 객체를 생성한다.                                     |
| File(URI uri)                     | URI에 따른 File 객체를 생성한다.                                                                         |


#1.4 InputStream과 OutputStream
- abstract 클래스를 통해서 제공
- 어떤 대상의 데이터를 읽을 때에는 InputStream의 자식 클래스를 통해서 읽으면 되며, 
데이터를 쓸 때에는 OutputStream의 자식 클래스를 통해서 쓰면 된다.
- close() 메소드로 항상 닫아주어야 한다.

## InputStream의 메소드들

| 리턴 타입    | 메소드 이름 및 매개 변수         | 설명                                                                                                                          |
|--------------|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| abstract int | read()                           | 스트림에서 다음 바이트를 읽는다. 이 클래스에 선언된 유일한 abstract 메소드다.                                                 |
| int          | read(byte[] b)                   | 매개 변수로 넘어온 바이트 배열에 데이터를 담는다. 리턴 값은 데이터를 담은 개수다.                                             |
| int          | read(byte[] b, int off, int len) | 매개 변수로 넘어온 바이트 배열에 특정 위치(off) 부터 지정한 길이(len) 만큼의 데이터를 담는다. 리턴 값은 데이터를 담은 개수다. |
| void         | close()                          | 스트림에서 작업중인 대상을 해제한다. 이 메소드를 수행한 이후에는 다른 메소드를 사용하여 데이터를 처리할 수 없다.              |

##InputStream을 확장한 주요 스트림 중 자주 사용하는 스트림

| 클래스            | 설명                                                                                                                                                                      |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FileInputSream    | 파일을 읽는데 사용한다. 주로 우리가 쉽게 읽을 수 있는 텍스트 파일을 읽기 위한 용도라기보다, 이미지와 같이바이트 코드로 된 데이터를 읽을 때 사용한다.                      |
| FilterInputStream | 이 클래스는 다른 입력 스트림을 포괄하며, 단순히 InputStream 클래스가 Override 되어 있다.(확장한 클래스들 = BufferedInputStream, DataInputStream, CheckedInputStream, ...) |
| ObjectInputStream | ObjectOutputStream으로 저장한 데이터를 읽는데 사용한다.                                                                                                                   |

##OutputStream의 메소드들
| 리턴 타입 | 메소드 이름 및 매개 변수          | 설명                                                                                |
|-----------|-----------------------------------|-------------------------------------------------------------------------------------|
| void      | write(byte[] b)                   | 매개 변수로 받은 바이트 배열(b)을 저장한다.                                         |
| void      | write(byte[] b, int off, int len) | 매개 변수로 받은 바이트 배열(b)의 특정 위치(off)부터 지정한 길이(len)만큼 저장한다. |
| void      | flush()                           | 버퍼에 쓰려고 대기하고 있는 데이터를 강제로 쓰도록 한다.                            |
| void      | close()                           | 쓰기 위해 열은 스트림을 해제한다. -> (꼭 닫아주어야 한다!)                                                |


