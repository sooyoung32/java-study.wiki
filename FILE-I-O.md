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

#1.5 Reader와 Writer
## Reader
- Stream은 byte를 다루기 위한 것이며, Reader와 Writer는 char 기반의 문자열을 처리하기 위한 클래스이다.
- InputStream에 선언되어 있는 메소드와 많이 중복되는 것을 볼 수 있다.
- Reader를 확장한 주요 클래스들 중 자주 사용되는 것은 BufferedReader, InputStreamReader가 있다.

| 리턴 타입     | 메소드 이름 및 매개 변수            | 설명                                                                                                             |
|---------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------|
| void          | reset()                             | 현재 위치를 mark() 메소드가 호출되었던 위치로 되돌린다.                                                          |
| int           | read()                              | 하나의 char를 읽는다.                                                                                            |
| int           | read(char[] cbuf)                   | 매개 변수로 넘어온 char 배열에 데이터를 담는다. 리턴 값은 데이터를 담은 개수다.                                  |
| abstract int  | read(char[] cbuf, int off, int len) | 매개 변수로 넘어온 char 배열에 특정 위치(off)부터 지정한 길이(len) 만큼의 데이터를 담는다.                       |
| int           | read(CharBuffer target)             | 매개 변수로 넘어온 CharBuffer 클래스의 객체에 데이터를 담는다. 리턴 값은 데이터를 담은 개수다.                   |
| abstract void | close()                             | Reader에서 작업중인 대상을 해제한다. 이 메소드를 수행한 이후에는 다른 메소드를 사용하여 데이터를 처리할 수 없다. |

##Writer
- 마찬가지로 abstract 클래스다.
- Writer에는 append()라는 메소드가 존재한다.

| 리턴 타입     | 메소드 이름 및 매개 변수                     | 설명                                                                                                                 |
|---------------|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Writer        | append(char c)                               | 매개 변수로 넘어온 char를 추가한다.                                                                                  |
| Writer        | append(CharSequence csq)                     | 매개 변수로 넘어온 CharSequence를 추가한다.                                                                          |
| Writer        | append(CharSequence csq, int start, int end) | 매개 변수로 넘어온 CharSequence를 추가하며, 씌여지는 해당 문자열의 시작 위치(start)와  끝 위치(end)를 지정하면 된다. |
| void          | write(char[] cbuf, int off, int len)         | 매개 변수로 넘어온 char 배열의 특정 위치(off)에 부터 특정 길이(len) 만큼을 추가한다.                                 |
| abstract void | flush()                                      | 버퍼에 있는 데이터를 강제로 대상 리소스에 쓰도록 한다.                                                               |
| abstract void | close()                                      | 쓰기 위해 열은 스트림을 해제한다.                                                                                    |

#1.6 파일을 써보자
- 자바에서 char 기반의 내용을 파일로 쓰기 위해서는 FileWriter라는 클래스를 사용한다.

| 생성자                                | 설명                                                                                                                                                     |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| FileWriter(File file)                 | File 객체를 매개 변수로 받아 객체를 생성한다.                                                                                                            |
| FileWriter(File file, boolean append) | File 객체를 매개 변수로 받아 객체를 생성한다. append 값을 통하여 해당 파일의 뒤에 붙일지(append = true), 해당 파일을 덮어 쓸지(append = false)를 정한다. |
| FileWriter(String fileName)           | 지정한 문자열의 디렉터리와 파일 이름에 해당하는 객체를 생성한다.                                                                                         |

but) Writer에 있는 write()나 append() 메소드를 사용하여 데이터를 쓰면, 메소드를 호출했을 때마다 파일에 쓰기 때문에 매우 비효율적이다. 이러한 단점을 보완하기 위해서 BufferedWriter라는 클래스가 있다.

| 생성자                               | 설명                                                                                                                    |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| BufferedWriter(Writer out)           | Writer 객체를 매개 변수로 받아 객체를 생성한다.                                                                         |
| BufferedWriter(Writer out, int size) | Writer 객체를 매개 변수로 받아 객체를 생성한다. 그리고, 두 번째 매개 변수에 있는 size를 사용하여, 버퍼의 크기를 정한다. |

````java
package e.io;

import static java.io.File.separator;

import java.io.*;

public class ManageTextFile{
	public static void main(String[] args){
    	ManageTextFile manager = new ManageTextFile();
        int numberCount = 10;
        String fullpath = "C:\\"+"basicjava"+separator+"text"+separator+"numbers.txt";
        manager.writeFile(fullpath, numberCount);
    }
}
public void writeFile(String fileName, int numberCount){
	FileWriter fileWriter = null;
    BufferedWriter bufferedWriter = null;
    try{
    	fileWriter = new FileWriter(fileName);
        bufferedWriter = new BufferedWriter(fileWriter);
        for(int loop=0;loop<=numberCount;loop++){
        	bufferedWriter.write(Integer.toString(loop));
            bufferedWriter.newLine();
        }
        System.out.println("Write success");
    }catch(IOException ie){
    	ie.printStackTrace();
	}catch(Exception e){
    	e.printStackTrace();
    }finally{
    	if(bufferedWriter != null){
        	try{
            	bufferedWriter.close();
            }catch(IOException ie){
            	ie.printStackTrace();
            }
        }
    }
}
````
#1.7 텍스트 파일을 읽어보자

````java
public void readFile(String fileName){
	FileReader fileReader = null;
    BufferedReader bufferedReader = null;
    try{
    	fileReader = new FileReader(fileName);
        bufferedReader = new BufferedReader(fileReader);
        String data;
        while((data = bufferedReader.readLine()) != null){
        	System.out.println(data);
        }
        System.out.println("Read Success");
	}catch(IOException ie){
    	ie.printStackTrace();
    }catch(Exception e){
    	e.printStackTrace();
    }finally{
    	if(bufferedReader != null){
        	try{
            	bufferedReader.close();
            }catch(IOException ie){
            	ie.printStackTrace();
            }
        }
        if(fileReader != null)
        {
        	try{
            	fileReader.close();
			}catch(IOException ie){
            	ie.printStackTrace();
            }
        }
    }
    
    public static void main(String[] args){
    	ManageTextFile manager = new ManageTextFile();
        int numberCount = 10;
        String fullpath = "C:\\"+"basicjava"+separator+"text"+separator+"numbers.txt";
        manager.writeFile(fullPath, numberCount);
        manager.readFile(fullPath);
    }
}
````

#2.1 내부 클래스

## 내부 클래스(inner class)란?
- 클래스 내에 선언된 클래스이다.
- 내부 클래스에서 외부 클래스의 멤버들을 쉽게 접근할 수 있고, 코드의 복잡성을 줄일 수 있다(캡슐화).

| 내부 클래스                     | 특 징                                                                                                                                                               |
|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 인스턴스 클래스(instance class) | 외부 클래스의 멤버변수 선언위치에 선언하며, 외부 클래스의 인스턴스 멤버처럼 다루어진다. 주로 외부 클래스의인스턴스멤버들과 관련된 작업에 사용될 목적으로 선언된다.  |
| 스태틱 클래스(static class)     | 외부 클래스의 멤버변수 선언위치에 선언하며, 외부 클래스의 static멤버처럼 다루어진다. 주로 외부 클래스의 static멤버, 특히 static메서드에서 사용될 목적으로 선언된다. |
| 지역 클래스(local class)        | 외부 클래스의 메서드나 초기화 블럭 안에 선언하며, 선언된 영역 내부에서만 사용될 수 있다.                                                                            |
| 익명 클래스(anonymous class)    | 클래스의 선언과 객체의 생성을 동시에 하는 이름없는 클래스(일회용).                                                                                                  |

````java
class InnerEx1{
	class InstanceInner{
		int iv = 100;
		static int cv = 100;  // 에러 -> static 변수를 선언할 수 없다.
		final static int CONST = 100; // final static은 상수이므로 허용한다.
	}
	
	static class StaticInner{
		int iv = 200;
		static int cv = 200; // static 클래스만 static멤버를 정의할 수 있다.
	}
	
	void myMethod(){
		class LocalInner{
			int iv = 300;
			static int cv = 300;  // 에러 -> static 변수를 선언할 수 없다.
			final static int CONST = 300; // final static은 상수이므로 허용한다.
		}
	}

	public static void main(String[] args) 
	{
		System.out.println(InstanceInner.CONST);
		System.out.println(StaticInner.cv);
	}
}


실행 결과는 : 100
             200
````

---------------------------------------------------------------------------------------------------------
````java
class DOuter 
{
	private int i;
	private void m1(){
		System.out.println("m1()");
	}
	class DInner
	{
		int j;
		void m2(){
			System.out.println("m2()");
		}
		class DInnerInner
		{
			void use(){
				System.out.println("i : " + i);
				m1();
				System.out.println("j : " + j);
				m2();
			}
		}
	}
	static class DInner2
	{
		int k;
		void m3(){
			System.out.println("m3()");
		}
	}
	static interface DInner3
	{
	}
}
interface OutInter
{
	static interface InInter
	{
	}
}
class D 
{
	public static void main(String[] args) 
	{
	    /*DOuter out = new DOuter();
		System.out.println("out.i : " + out.i);
		out.m1();

		DOuter.DInner in = out.new DInner();
		System.out.println("in.j : "  + in.j);
		in.m2();

		DOuter.DInner2 in2 = new DOuter.DInner2();
		System.out.println("in2.k : "  + in2.k);
		in2.m3();*/
        
		DOuter out = new DOuter();
		DOuter.DInner in = out.new DInner();
		DOuter.DInner.DInnerInner inin = in.new DInnerInner();
		inin.use();
	}
}

````

# 3.1 Garbage Collection

## 특징
- 객체들은 힙에 생성된다.
- GC는 GC 대상이 되는 객체들을 힙에서 제거하기 위해 JVM에서 제공되는 메카니즘이다.
- GC는 Garbage Collector라고 불리는 데몬 쓰레드에 의해 수행된다.
- GC를 강제로 수행할 수는 없다. JVM이 힙 사이즈에 기반해서 GC가 필요할 경우에만 수행된다.
- GC 요청을 보내기 위한 System.gc(), Runtime.gc()가 있지만 GC를 보장하지는 않는다(별로 안좋다).

##객체는 언제 Garbage Collection의 대상이 될까?
- 모든 객체 참조가 null일 경우
- 객체가 블럭 안에서 생성되고 블럭이 종료되었을 경우
- 부모 객체가 null이 되었을 경우, 자식 또는 포함된 객체들은 자동적으로 GC 대상이 된다.
- 객체가 WeakHashMap의 참조만 가지고 있을 경우

http://aroundck.tistory.com/9

