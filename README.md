# object-class01
### mondai 01
```java
public class HelloWorld {
    public static void main(String[] args) {
      
        for(int i = 0; i < 10; i++) {
            for(int j = 0; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
        
        System.out.println();
        
    for(int i = 0; i < 10; i++) {
            for(int j = 0; j < 10 - i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
        
        System.out.println();
     
        
        for(int i = 0; i < 10; i++) {
            for(int j = 0; j < 9 - i; j++) {
                System.out.print(" ");
            }
            for(int j = 0; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
        
        System.out.println();
        
       
        for(int i = 0; i < 10; i++) {
            for(int j = 0; j < i; j++) {
                System.out.print(" ");
            }
            for(int j = 0; j < 10 - i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
    }
}
```
<img width="629" height="509" alt="과제1 (2)" src="https://github.com/user-attachments/assets/66f34e74-3663-4b15-a900-aa79d8a676c0" />

### mondai 02
```java
public class HelloWorld {
    public static void main(String[] args) {
        long a = 1;
        long b = 1;
        
        System.out.print(a + " " + b + " ");
        
        for(int i = 3; i <= 20; i++) {
            long next = a + b;
            System.out.print(next + " ");
            a = b;
            b = next;
        }
        System.out.println("\n");
    }
}
```
<img width="605" height="327" alt="스크린샷 2026-09-07 152000" src="https://github.com/user-attachments/assets/dfab2b7a-9587-4977-bfca-2650067c8241" />

### mondai 03
```java
public class HelloWorld {
    public static void main(String[] args) {
    	
    	long prev = 1;
        long curr = 1;
        
        for(int i = 2; i <= 20; i++) {
            long next = prev + curr;
            double ratio = (double) next / curr;
            System.out.printf("%d/%d=%.3f  ", next, curr, ratio);
            if((i - 1) % 4 == 0) {
                System.out.println();
            }
            prev = curr;
            curr = next;
        }
        System.out.println("\n");
    }
}
```
<img width="612" height="358" alt="스크린샷 2026-09-07 152706" src="https://github.com/user-attachments/assets/57affec6-cd84-4892-8b38-86a2d8563c00" />

### mondai 04
```java
public class HelloWorld {
    public static void main(String[] args) {
    	for(int j = 1; j <= 9; j++) {
            for(int i = 1; i <= 9; i++) {
                System.out.print(i + "*" + j + "=" + (i * j) + "\t");
            }
            System.out.println();
        }
    }
}
```
<img width="634" height="176" alt="스크린샷 2026-09-07 152843" src="https://github.com/user-attachments/assets/d3acdcb5-c50f-4f34-afc1-77212d18a8e2" />

### mondai 05-1
```java
public class HelloWorld {
    public static void main(String[] args) {
      
        int i;
     double j=0;
        int h=0;
  
        double a=0;
      
        for(i=1; i<1000;i++) {
        
        	if(i%2==1){
                
                j=4.0/(h*2+1);
                h++;
               a+=j;
               
                    
            }
            
        	if(i%2==0){
                
              j=4.0/(h*2+1);
                h++;
              a-=j;
                
                    
            }
            
        }
        
            System.out.printf("%.4f",a);
            
             
        	
    }
}
```
<img width="1543" height="725" alt="스크린샷 2026-09-08 150033" src="https://github.com/user-attachments/assets/166225c0-c1cd-477c-ab76-4902f1c8475c" />

### mondai 05-2
```java
public class HelloWorld {
    public static void main(String[] args) {
      
        int i;
     double j=0;
        int h=0;
        double k=0;
        double a=0;
      
        for(i=0; i<1000;i++) {
        
        	if(i%2==0){
             k = Math.pow(3, i); 
                j=(1.0* Math.sqrt(12))/(k*(h*2+1));
                h++;
               a+=j;
               
                    
            }
            
        	if(i%2==1){
                 k = Math.pow(3, i); 
              j=(1.0* Math.sqrt(12))/(k*(h*2+1));
                h++;
              a-=j;
                
                    
            }
            
        }
        
            System.out.printf("%.4f",a);
            
             
        	
    }
}
```
<img width="1530" height="696" alt="스크린샷 2026-09-08 152721" src="https://github.com/user-attachments/assets/07088f93-4032-43df-9da9-10394d7342da" />

### mondai 06
```java
public class HelloWorld {
    public static void main(String[] args) {
        int n=6;
         
    for(int i=0; i<n;i++)
        {
            for( int j=0; j<n-i-1;j++){
            System.out.printf(" ");}
              int a =1;
            for(int k=0;k<=i;k++){
                System.out.printf("%-4d",a);
                    a=a*(i-k)/(k+1);
            }
                 System.out.println();
        }
    }
}
```
<img width="1305" height="592" alt="스크린샷 2026-09-08 160146" src="https://github.com/user-attachments/assets/905ebc52-b5bb-42c7-a371-390603caf260" />

### mondai 07
```java
public class Helloworld {
    public static void main(String[] args) {

        int[] data = new int[20];

       
        for (int i = 0; i < 20; i++) {
            data[i] = (int)(Math.random() * 100);
        }

      
        for (int a = 0; a < data.length - 1; a++) {

            
            int min = a;

          
            for (int b = a + 1; b < data.length; b++) {
                if (data[b] < data[min]) {
                    min = b;
                }
            }

          
            int temp = data[a];
            data[a] = data[min];
            data[min] = temp;
        }

    
        for (int i = 0; i < data.length; i++) {
            System.out.println(data[i]);
        }
    }
}
```
<img width="708" height="545" alt="image" src="https://github.com/user-attachments/assets/4426feff-16cf-455a-93e5-9e1c03cba208" />

### mondai 08
```java
public class helloworld {
    public static void main(String[] args) {

        int score[][] = new int[30][5];

        // 점수 생성
        for (int i = 0; i < 30; i++) {
            for (int j = 0; j < 4; j++) {
                score[i][j] = (int)(Math.random() * 101);
            }
        }

        // 총점 계산
        for (int i = 0; i < 30; i++) {
            score[i][4] = score[i][0]
                        + score[i][1]
                        + score[i][2]
                        + score[i][3];
        }

        // 출력
        System.out.println("번호\t국어\t영어\t수학\t과학\t총점");

        for (int i = 0; i < 30; i++) {
            System.out.printf("%d\t%d\t%d\t%d\t%d\t%d%n",
                    i + 1,
                    score[i][0],
                    score[i][1],
                    score[i][2],
                    score[i][3],
                    score[i][4]);
        }
    }
}
```
<img width="364" height="511" alt="image" src="https://github.com/user-attachments/assets/1df0e043-a329-4817-9716-ed8894db664c" />

### mondai 10
```java
public class Helloworld {
    public static void main(String[] args) {
        int arrayCount = 1000;
        int maxValue = 100;
        int binSize = 10;
        int displayScale = 5;
        if (args.length >= 4) {
            arrayCount = Integer.parseInt(args[0]);
            maxValue = Integer.parseInt(args[1]);
            binSize = Integer.parseInt(args[2]);
            displayScale = Integer.parseInt(args[3]);
        }

        int[] data = new int[arrayCount];

        for (int i = 0; i < arrayCount; i++) {
            data[i] = (int) (Math.random() * maxValue);
        }

        int binCount = (maxValue + binSize - 1) / binSize;
        int[] histogram = new int[binCount];

        for (int i = 0; i < arrayCount; i++) {
            int bin = data[i] / binSize;
            histogram[bin]++;
        }

        for (int i = 0; i < binCount; i++) {
            int start = i * binSize;
            int end = Math.min(start + binSize - 1, maxValue - 1);

            System.out.printf("%2d~%-2d\t", start, end);

            int count = histogram[i] / displayScale;

            for (int j = 0; j < count; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```
<img width="375" height="311" alt="image" src="https://github.com/user-attachments/assets/8e406536-625d-42d7-b22f-d1c4955cfb63" />

### mondai 11
```java
public class HELLOWORLD {
public static void main(String[] args) {//문자열의 타입      
		int array_count;
		if(args.length !=1)
			return;
		array_count = Integer.parseInt(args[0]);//이걸 하는 이유는 기존 string[]args은 문자열 이름을 저장하는데 Integer.parseInt(args[0])은 정수형으로 전환 args[0에 인자값을 바탕으로 배열의 크기를 정한다는 뜻 
		int[] arr = new int[array_count];// 배열의 크기(인자값)을 바탕으로 새로운 배열 생성
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*100);
		}
		for (int i=0; i<array_count; i++) {
			System.out.print(arr[i] + " ");  
		}
		System.out.println();
		double sum = 0;
		for (int i=0; i<array_count; i++) {
			sum+=arr[i];
		}
		System.out.printf("arithematic mean : = %f\n", sum/array_count);
		double prod = 1;
		for (int i=0; i<array_count; i++) {
			prod*=arr[i];
		}
		System.out.printf("geometric mean : = %f\n", Math.pow(prod, 1.0/array_count));
    double six =1;
    for (int i=0; i<array_count; i++){
        six+=1.0/arr[i];//(double)1이나 1.0을 사용해야함 아니면 정수 나눗셈이 되어버림 0만출력
        
    }  System.out.printf("hamonoic mean : = %f\n", array_count/six );
    int[] sortedArr = arr.clone();
        java.util.Arrays.sort(sortedArr);
        double median;
        if (array_count % 2 == 0) {
            median = (sortedArr[array_count / 2 - 1] + sortedArr[array_count / 2]) / 2.0;
        } else {
            median = sortedArr[array_count / 2];
        }
        System.out.printf("median           : = %f\n", median);
		
	}
}
```
<img width="1566" height="327" alt="image" src="https://github.com/user-attachments/assets/1d1fa480-693d-4096-b6b0-de8007cc5a5b" />

### mondai 13
```java
import java.util.Scanner;
public class miniCalculator {
  public static void main(String[] args) {
       Scanner scanner = new Scanner(System.in);//scanner라는 클래스 사용해서 키보드 입력을 받음
    while(true) {// 종료 조건없이 사용자가 새로운 새 계산식을 입력하도록 유도
    
      String inputString = scanner.nextLine();//한 줄 입력 전체를 문자열로 받음
      System.out.println(inputString);
      String[] arr = inputString.split(" "); 
      int result= Integer.parseInt(arr[0]);
        for(int i=1; i<arr.length; i+=2){
            String op=arr[i];
            int num = Integer .parseInt(arr[i+1]);
            if(op.equals("+"))result+=num;
             if(op.equals("-"))result-=num;
             if(op.equals("#"))result*=num;
             if(op.equals("/"))result/=num;
            
        }
      System.out.println(result);

		
	}
  }
}
```
<img width="1058" height="313" alt="image" src="https://github.com/user-attachments/assets/d9e84151-fedf-40ee-a9e5-c754df6d97d4" />

### mondai 14
```java
public class NumbersTest {
    public static void main(String[] args) {
        int size = 100;
        int data[] = new int[size];
        for (int i = 0; i < size; i++)
            data[i] = (int) (Math.random() * 100) + 1;   // 1~100 (0이 있으면 기하·조화평균이 0이 됨)
 
        HelloWorld obj = new HelloWorld(data);
 
        System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
        System.out.printf("Geometric Mean  : %5.2f\n", obj.getGeometricMean());
        System.out.printf("Harmonic Mean   : %5.2f\n", obj.getHarmonicMean());
        System.out.printf("Median          : %d\n", obj.getMedian());
 
        obj.printFrequencyTable(0, 100, 10);
        obj.drawHistogram(0, 100, 10, 10);   // min, max, bin_size, display_scale
    }
}
```
```java
public class HelloWorld {
    int num[];
 
    HelloWorld(int num[]) {
        this.num = num;
    }
 
    // 합계
    double getTotal() {
        double sum = 0;
        for (int i = 0; i < num.length; i++) sum += num[i];
        return sum;
    }
 
    // 산술평균 = 합 / n
    double getArithmaticMean() {
        return getTotal() / num.length;
    }
 
    // 조화평균 = n / (1/x1 + 1/x2 + ... + 1/xn)
    // 값 중에 0이 있으면 1/0 이 되므로 0을 반환
    double getHarmonicMean() {
        double sum = 0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0) return 0;
            sum += 1.0 / num[i];
        }
        return num.length / sum;
    }
 
    // 기하평균 = (x1 * x2 * ... * xn)^(1/n)
    // 그냥 곱하면 오버플로가 나므로 로그의 평균을 구한 뒤 exp로 되돌림
    // 값 중에 0이 있으면 곱이 0이므로 0을 반환
    double getGeometricMean() {
        double logSum = 0;
        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0) return 0;
            logSum += Math.log(num[i]);
        }
        return Math.exp(logSum / num.length);
    }
 
    // 중앙값: 정렬 후 가운데 값 (짝수 개면 가운데 두 값의 평균)
    int getMedian() {
        sorting();
        int n = num.length;
        if (n % 2 == 1) return num[n / 2];
        return (num[n / 2 - 1] + num[n / 2]) / 2;
    }
 
    // 오름차순 정렬 (버블 정렬)
    void sorting() {
        for (int i = 0; i < num.length - 1; i++) {
            for (int j = 0; j < num.length - 1 - i; j++) {
                if (num[j] > num[j + 1]) {
                    int temp = num[j];
                    num[j] = num[j + 1];
                    num[j + 1] = temp;
                }
            }
        }
    }
 
    // 각 계급(bin)에 속하는 값의 개수(도수)를 셈
    int[] getFrequency(int start, int end, int binCount) {
        int[] freq = new int[binCount];
        double binSize = (double) (end - start) / binCount;
        for (int i = 0; i < num.length; i++) {
            if (num[i] < start || num[i] > end) continue;   // 범위 밖은 제외
            int idx = (int) ((num[i] - start) / binSize);
            if (idx == binCount) idx--;                      // end 값은 마지막 계급에 포함
            freq[idx]++;
        }
        return freq;
    }
 
    // 도수분포표: 계급 / 도수 / 상대도수 / 누적도수
    void printFrequencyTable(int start, int end, int binCount) {
        int[] freq = getFrequency(start, end, binCount);
        double binSize = (double) (end - start) / binCount;
        int cumulative = 0;
 
        System.out.println("\n[도수분포표]");
        System.out.println("   계급        도수   상대도수   누적도수");
        System.out.println("------------------------------------------");
        for (int i = 0; i < binCount; i++) {
            cumulative += freq[i];
            int low = (int) (start + i * binSize);
            int high = (int) (start + (i + 1) * binSize);
            System.out.printf("%3d 이상 %3d 미만 %4d %9.2f %9d%n",
                    low, high, freq[i], (double) freq[i] / num.length, cumulative);
        }
        System.out.println("------------------------------------------");
        System.out.printf("   합계         %4d %9.2f%n", cumulative, (double) cumulative / num.length);
    }
 
    
    void drawHistogram(int start, int end, int binCount, int scale) {
        int[] freq = getFrequency(start, end, binCount);
        double binSize = (double) (end - start) / binCount;
 
        int max = 0;
        for (int f : freq) if (f > max) max = f;
        if (max == 0) {
            System.out.println("범위 안에 데이터가 없습니다.");
            return;
        }
 
        // 각 막대의 높이 계산
        int[] height = new int[binCount];
        for (int i = 0; i < binCount; i++)
            height[i] = (int) Math.round((double) freq[i] * scale / max);
 
        System.out.println("\n[히스토그램]");
        for (int row = scale; row >= 1; row--) {
            for (int i = 0; i < binCount; i++)
                System.out.print(height[i] >= row ? " ### " : "     ");
            System.out.println();
        }
 
        // x축
        for (int i = 0; i < binCount; i++) System.out.print("-----");
        System.out.println();
 
        // 도수
        for (int i = 0; i < binCount; i++) System.out.printf("%4d ", freq[i]);
        System.out.println("  ← 도수");
 
        // 계급 시작값
        for (int i = 0; i < binCount; i++) System.out.printf("%4d ", (int) (start + i * binSize));
        System.out.println("  ← 계급");
    }
}
 ```
<img width="1269" height="437" alt="image" src="https://github.com/user-attachments/assets/6bb66868-0f52-4dfc-ab4d-d6ce7f5f7ecb" />

### 2048 GUI ###
```
package game2048;

import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.prefs.Preferences;
import javax.swing.*;

/**
 * 2048 게임 (Swing GUI)
 * 조작: 방향키 또는 WASD 로 이동, R 새 게임, Z 한 번 되돌리기
 */
public class Game2048 extends JPanel {

    private static final int SIZE = 4;
    private static final int TILE = 100;
    private static final int GAP = 12;
    private static final int TOP = 110;           // 위쪽 점수판 높이
    private static final int BOARD = SIZE * TILE + (SIZE + 1) * GAP;

    private static final Color BG = new Color(0x1E2230);
    private static final Color BOARD_BG = new Color(0x2B3042);
    private static final Color EMPTY = new Color(0x363C52);
    private static final Color TEXT = new Color(0xECEFF7);
    private static final Color MUTED = new Color(0x9AA3BD);

    private int[][] grid = new int[SIZE][SIZE];
    private int[][] prevGrid;
    private int score, prevScore, best;
    private boolean won, keepGoing, over;
    private final Random rnd = new Random();
    private final Preferences prefs = Preferences.userNodeForPackage(Game2048.class);

    // 새로 생긴 타일 / 합쳐진 타일 표시용 (짧은 확대 효과)
    private final boolean[][] fresh = new boolean[SIZE][SIZE];
    private final boolean[][] merged = new boolean[SIZE][SIZE];
    private float pop = 1f;
    private final Timer popTimer;

    public Game2048() {
        setPreferredSize(new Dimension(BOARD + 40, BOARD + TOP + 40));
        setBackground(BG);
        setFocusable(true);
        best = prefs.getInt("best", 0);

        popTimer = new Timer(15, e -> {
            pop = Math.min(1f, pop + 0.12f);
            if (pop >= 1f) ((Timer) e.getSource()).stop();
            repaint();
        });

        addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                switch (e.getKeyCode()) {
                    case KeyEvent.VK_LEFT, KeyEvent.VK_A -> move(0);
                    case KeyEvent.VK_UP, KeyEvent.VK_W -> move(1);
                    case KeyEvent.VK_RIGHT, KeyEvent.VK_D -> move(2);
                    case KeyEvent.VK_DOWN, KeyEvent.VK_S -> move(3);
                    case KeyEvent.VK_R -> newGame();
                    case KeyEvent.VK_Z -> undo();
                    case KeyEvent.VK_ENTER -> { if (won && !keepGoing) { keepGoing = true; repaint(); } }
                    default -> { }
                }
            }
        });

        addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                requestFocusInWindow();
                if (newGameButton().contains(e.getPoint())) newGame();
            }
        });

        newGame();
    }

    private Rectangle newGameButton() {
        return new Rectangle(20 + BOARD - 130, 62, 130, 36);
    }

    private void newGame() {
        grid = new int[SIZE][SIZE];
        prevGrid = null;
        score = 0;
        won = keepGoing = over = false;
        clearMarks();
        addRandom();
        addRandom();
        startPop();
    }

    private void undo() {
        if (prevGrid == null) return;
        grid = prevGrid;
        score = prevScore;
        prevGrid = null;
        over = false;
        clearMarks();
        repaint();
    }

    private void clearMarks() {
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) { fresh[r][c] = false; merged[r][c] = false; }
    }

    private void addRandom() {
        List<int[]> empty = new ArrayList<>();
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                if (grid[r][c] == 0) empty.add(new int[]{r, c});
        if (empty.isEmpty()) return;
        int[] p = empty.get(rnd.nextInt(empty.size()));
        grid[p[0]][p[1]] = rnd.nextInt(10) == 0 ? 4 : 2;
        fresh[p[0]][p[1]] = true;
    }

    /** dir: 0=왼쪽, 1=위, 2=오른쪽, 3=아래. 판을 돌려서 항상 '왼쪽으로 밀기'로 처리 */
    private void move(int dir) {
        if (over || (won && !keepGoing)) return;

        int[][] before = copy(grid);
        int beforeScore = score;
        clearMarks();

        int[][] g = rotate(grid, dir);
        boolean[][] m = new boolean[SIZE][SIZE];
        boolean moved = false;

        for (int r = 0; r < SIZE; r++) {
            int[] line = new int[SIZE];
            int n = 0;
            for (int c = 0; c < SIZE; c++) if (g[r][c] != 0) line[n++] = g[r][c];

            int[] out = new int[SIZE];
            int k = 0;
            for (int i = 0; i < n; i++) {
                if (i + 1 < n && line[i] == line[i + 1]) {
                    out[k] = line[i] * 2;
                    score += out[k];
                    m[r][k] = true;
                    if (out[k] == 2048) won = true;
                    i++;
                } else {
                    out[k] = line[i];
                }
                k++;
            }
            for (int c = 0; c < SIZE; c++) {
                if (g[r][c] != out[c]) moved = true;
                g[r][c] = out[c];
            }
        }

        if (!moved) return;

        grid = rotateBack(g, dir);
        boolean[][] mb = rotateBackBool(m, dir);
        for (int r = 0; r < SIZE; r++) System.arraycopy(mb[r], 0, merged[r], 0, SIZE);

        prevGrid = before;
        prevScore = beforeScore;
        addRandom();

        if (score > best) { best = score; prefs.putInt("best", best); }
        if (!canMove()) over = true;
        startPop();
    }

    private boolean canMove() {
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) {
                if (grid[r][c] == 0) return true;
                if (c + 1 < SIZE && grid[r][c] == grid[r][c + 1]) return true;
                if (r + 1 < SIZE && grid[r][c] == grid[r + 1][c]) return true;
            }
        return false;
    }

    private void startPop() {
        pop = 0.5f;
        popTimer.restart();
        repaint();
    }

    // ---------- 판 돌리기 (시계 반대 방향으로 dir 번) ----------
    private static int[][] copy(int[][] a) {
        int[][] b = new int[SIZE][];
        for (int i = 0; i < SIZE; i++) b[i] = a[i].clone();
        return b;
    }

    private static int[][] rotCCW(int[][] a) {
        int[][] b = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                b[SIZE - 1 - c][r] = a[r][c];
        return b;
    }

    private static int[][] rotCW(int[][] a) {
        int[][] b = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++)
                b[c][SIZE - 1 - r] = a[r][c];
        return b;
    }

    private static int[][] rotate(int[][] a, int dir) {
        int[][] b = copy(a);
        for (int i = 0; i < dir; i++) b = rotCCW(b);
        return b;
    }

    private static int[][] rotateBack(int[][] a, int dir) {
        int[][] b = copy(a);
        for (int i = 0; i < dir; i++) b = rotCW(b);
        return b;
    }

    private static boolean[][] rotateBackBool(boolean[][] a, int dir) {
        int[][] t = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) t[r][c] = a[r][c] ? 1 : 0;
        t = rotateBack(t, dir);
        boolean[][] b = new boolean[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++)
            for (int c = 0; c < SIZE; c++) b[r][c] = t[r][c] == 1;
        return b;
    }

    // ---------- 그리기 ----------
    private static Color tileColor(int v) {
        return switch (v) {
            case 2 -> new Color(0x4A5578);
            case 4 -> new Color(0x51658F);
            case 8 -> new Color(0x2F8F9D);
            case 16 -> new Color(0x2BA88B);
            case 32 -> new Color(0x6DB34F);
            case 64 -> new Color(0xC2A23A);
            case 128 -> new Color(0xE08A3C);
            case 256 -> new Color(0xE36A4A);
            case 512 -> new Color(0xD94C6A);
            case 1024 -> new Color(0xB04DC9);
            case 2048 -> new Color(0x7B5CFF);
            default -> new Color(0x111111);
        };
    }

    @Override
    protected void paintComponent(Graphics g0) {
        super.paintComponent(g0);
        Graphics2D g = (Graphics2D) g0;
        g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        int ox = 20, oy = TOP;

        // 제목과 점수
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 44));
        g.drawString("2048", ox, 60);
        drawScoreBox(g, ox + BOARD - 230, 12, "점수", score);
        drawScoreBox(g, ox + BOARD - 110, 12, "최고", best);

        g.setFont(new Font("SansSerif", Font.PLAIN, 13));
        g.setColor(MUTED);
        g.drawString("방향키/WASD 이동 · Z 되돌리기 · R 새 게임", ox, 88);

        Rectangle b = newGameButton();
        g.setColor(new Color(0x7B5CFF));
        g.fillRoundRect(b.x, b.y, b.width, b.height, 10, 10);
        g.setColor(Color.WHITE);
        g.setFont(new Font("SansSerif", Font.BOLD, 15));
        drawCentered(g, "새 게임", b.x + b.width / 2, b.y + b.height / 2);

        // 판
        g.setColor(BOARD_BG);
        g.fillRoundRect(ox, oy, BOARD, BOARD, 16, 16);

        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                int x = ox + GAP + c * (TILE + GAP);
                int y = oy + GAP + r * (TILE + GAP);
                int v = grid[r][c];
                if (v == 0) {
                    g.setColor(EMPTY);
                    g.fillRoundRect(x, y, TILE, TILE, 10, 10);
                    continue;
                }
                float s = 1f;
                if (fresh[r][c]) s = pop;
                else if (merged[r][c]) s = 1f + 0.12f * (float) Math.sin(Math.PI * pop);
                int w = Math.round(TILE * s);
                int dx = x + (TILE - w) / 2, dy = y + (TILE - w) / 2;
                g.setColor(tileColor(v));
                g.fillRoundRect(dx, dy, w, w, 10, 10);

                g.setColor(Color.WHITE);
                int fs = v < 100 ? 44 : v < 1000 ? 38 : v < 10000 ? 30 : 24;
                g.setFont(new Font("SansSerif", Font.BOLD, Math.max(10, Math.round(fs * s))));
                drawCentered(g, String.valueOf(v), x + TILE / 2, y + TILE / 2);
            }
        }

        if (over) overlay(g, ox, oy, "게임 오버", "R: 새 게임   Z: 되돌리기");
        else if (won && !keepGoing) overlay(g, ox, oy, "2048 달성!", "Enter: 계속하기   R: 새 게임");
    }

    private void drawScoreBox(Graphics2D g, int x, int y, String label, int value) {
        g.setColor(BOARD_BG);
        g.fillRoundRect(x, y, 100, 44, 10, 10);
        g.setColor(MUTED);
        g.setFont(new Font("SansSerif", Font.BOLD, 11));
        drawCentered(g, label, x + 50, y + 13);
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 18));
        drawCentered(g, String.valueOf(value), x + 50, y + 31);
    }

    private void overlay(Graphics2D g, int ox, int oy, String title, String sub) {
        g.setColor(new Color(20, 22, 32, 200));
        g.fillRoundRect(ox, oy, BOARD, BOARD, 16, 16);
        g.setColor(TEXT);
        g.setFont(new Font("SansSerif", Font.BOLD, 40));
        drawCentered(g, title, ox + BOARD / 2, oy + BOARD / 2 - 16);
        g.setColor(MUTED);
        g.setFont(new Font("SansSerif", Font.PLAIN, 15));
        drawCentered(g, sub, ox + BOARD / 2, oy + BOARD / 2 + 28);
    }

    private static void drawCentered(Graphics2D g, String s, int cx, int cy) {
        FontMetrics fm = g.getFontMetrics();
        int x = cx - fm.stringWidth(s) / 2;
        int y = cy - (fm.getAscent() + fm.getDescent()) / 2 + fm.getAscent();
        g.drawString(s, x, y);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame f = new JFrame("2048");
            Game2048 game = new Game2048();
            f.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            f.setContentPane(game);
            f.pack();
            f.setResizable(false);
            f.setLocationRelativeTo(null);
            f.setVisible(true);
            game.requestFocusInWindow();
        });
    }
}
```
<img width="627" height="790" alt="image" src="https://github.com/user-attachments/assets/f6e89678-fca6-4acd-9d5b-0f399ae1d8e7" />

