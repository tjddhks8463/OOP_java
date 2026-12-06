# OOP2026
### Homework1
```java
public class homework1{

	public static void main(String[] args) {
        int i , j;
        for(i=0; i<=10; i++) {
            for(j=0; j<=i; j++) {
            System.out.print("#");
        }
            System.out.print(" ");
            System.out.println();
            }
        for(i=10; i>=0; i--) {
            for(j=0; j<i; j++) {
            System.out.print(" ");
        }
            for(; j<=10; j++) {
            System.out.print("#");
            }
            System.out.println();
        }
        for(i=10; i>=0; i--) {
            for(j=0; j<=i; j++) {
            System.out.print("#");
        }
            for(; j<=10; j++) {
            System.out.print(" ");
        }
            System.out.println();
            }
        for(i=0; i<=10; i++) {
            for(j=0; j<=i-1; j++) {
            System.out.print(" ");
        }
            for(; j<=10; j++) {
            System.out.print("#");
        }
            System.out.println();
            }

	}

}
```
![Alt homework11](./homework1.jpg)
# OOP2026
### Homework2
```java
public class homework2 {
    public static void main(String[] args) {
        long[] fib = new long[20];
        fib[0] = 1;
        fib[1] = 1;

        for (int i = 2; i < 20; i++) {
            fib[i] = fib[i - 1] + fib[i - 2];
        }

        for (int i = 0; i < 20; i++) {
            System.out.print(fib[i] + " ");
        }
    }
}
```
![Alt homework11](./homework2.jpg)
# OOP2026
### Homework3
```java
public class homework3 {
    public static void main(String[] args) {
        long[] fib = new long[22];
        fib[0] = 1;
        fib[1] = 1;

        for (int i = 2; i < 22; i++) {
            fib[i] = fib[i - 1] + fib[i - 2];
        }

        for (int i = 1; i <= 20; i++) {
            double ratio = (double) fib[i + 1] / fib[i];
            System.out.println(fib[i + 1] + "/" + fib[i] + "=" + ratio);
        }
    }
}
```
![Alt homework11](./homework3.jpg)
# OOP2026
### Homework4
```java
public class homework4 {
    public static void main(String[] args) {
        for (int row = 1; row <= 9; row++) {
            for (int col = 1; col <= 9; col++) {
                System.out.print(col + "*" + row + "=" + (col * row) + "\t");
            }
            System.out.println();
        }
    }
}
```
![Alt homework11](./homework4.jpg)
# OOP2026
### Homework5-1
```java

public class homework5 {
	public static void main(String []args){
		int n;
		int j =1;
		int i= 4;
		double pi =(double) i / j;
		System.out.println(i + '/'+ j);
		for(n=1;n<10000;n++) {
			j += 2;
			if (n % 2 == 1) {
				System.out.println(" - " + i+ '/'+ j);
				pi -= (double) i / j;
			} else {
				System.out.println(" + " + i+ '/'+ j);
				pi +=(double) i / j;
			}
			

		}
		System.out.println("\n");
		System.out.println("pi = "+ pi);
	}


}
```
![Alt homework11](./homework5-1.jpg)
# OOP2026
### Homework5-2
```java
public class homework6 {
	public static void main(String []args){
		int n;
		int j =1;
		int i= 3;
		double pi =(double) i / j;
		System.out.println(Math.sqrt(12));
		System.out.println("(1");
		pi = 1;
		for(n=1;n<50;n++) {
			if (n % 2 == 1) {
				System.out.println(" - " + 1+ '/'+ i * Math.pow(3,j));
				pi -= (double) 1 / (i * Math.pow(3,j));
			} else {
				System.out.println(" + " + 1+ '/'+ i * Math.pow(3,j));
				pi +=(double) 1 / (i * Math.pow(3,j))
						;
			}
			i += 2;
			j += 1;
		}
		
		System.out.print(')');
		System.out.println("\n");
		pi = Math.sqrt(12) * pi;
		
		System.out.println("pi = "+ pi);
	}


}
```
![Alt homework11](./homework5-2.jpg)
# OOP2026
### Homework6
```java
public class homework6 {
	public static void main(String []args){
		int i, n = 10;
		int array[] =new int[n];
		int binomial[][] =new int[n][n];
		float farr[] = new float[n];
		double darr[] = new double[n];
		for(i=0; i<n; i++) {
			binomial[i][0]=binomial[i][i]=1;
			for(int j = 1; j < i; j++) {
				binomial[i][j] = binomial[i - 1][j - 1] + binomial[i - 1][j];
			}
		}
		printArray(n, binomial);
	}
	public static void printArray(int n, int binomial[][]) {
			int i, j;
			for(i=0; i<=n; i++) {
				for(j=0;j<=i;j++) {
					System.out.print(binomial[i][j]+ " ");
				}
				System.out.println();
			}
		}
}
```
![Alt homework11](./homework6.jpg)
# OOP2026
### Homework7
```java
package homework;

public class homework7 {
    public static void main(String[] args) {
        int data[] = new int[20];

        for(int i=0; i<20; i++)
            data[i]=(int)(Math.random()*100);

        System.out.println("=== 정렬 전 데이터 ===");
        for(int i=0; i<20; i++)
            System.out.print(data[i] + " ");
        System.out.println("\n");

        for (int i = 0; i < data.length - 1; i++) {
            int minIndex = i; 


            for (int j = i + 1; j < data.length; j++) {
                if (data[j] < data[minIndex]) {
                    minIndex = j;
                }
            }

            int temp = data[minIndex];
            data[minIndex] = data[i];
            data[i] = temp;
        }

        
        System.out.println("=== 정렬 후 데이터 ===");
        for(int i=0; i<20; i++)
            System.out.print(data[i] + " ");
        System.out.println();
    }
}
```
![Alt homework11](./homework7.jpg)
# OOP2026
### Homework8
```java
package homework;

public class homework8 {
    public static void main(String[] args) {
        String[] subjects = {"국어", "영어", "수학", "과학"};
        int[] scores = new int[subjects.length];
        int totalSum = 0;

        System.out.println("=== 학생 성적표 ===");
        
        for (int i = 0; i < subjects.length; i++) {
            scores[i] = (int) (Math.random() * 101); 
            totalSum += scores[i];
            
            System.out.println(subjects[i] + " 성적: " + scores[i] + "점");
        }

        double average = (double) totalSum / subjects.length;

        System.out.println("---------------------------");
        System.out.println("총점: " + totalSum + "점");
        System.out.printf("평균: %.2f점\n", average);
    }
}
```
![Alt homework11](./homework8.jpg)
# OOP2026
### Homework10
```java
public class homework9{
	
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int array_count, max_value, bin_size, display_scale, hist_size;
		if(args.length !=4)
			return;
		array_count = Integer.parseInt(args[0]);
		max_value = Integer.parseInt(args[1]);
		bin_size = Integer.parseInt(args[2]);
		display_scale = Integer.parseInt(args[3]);
		hist_size = max_value/bin_size;
		
		int[] arr = new int[array_count];
		int[] hist = new int[hist_size];
		for (int i=0; i<array_count; i++) {
			arr[i] = (int) (Math.random()*max_value);
		}
		for (int i=0; i<array_count; i++) {
			System.out.print(arr[i] + " ");  
		}
		System.out.println();  
		
		for (int i=0; i<array_count; i++) {
			hist[arr[i]/bin_size]++;
		}
		for (int i=0; i<hist_size; i++) {
			System.out.print(hist[i] + " ");  
		}
		System.out.println();  
	}


	

}
```
![Alt homework11](./homework10.jpg)
# OOP2026
### Homework11
```java
package homework;

import java.util.Arrays;

public class homework11 {
    public static void main(String[] args) {
        int array_count;

        if (args.length < 1) {
            array_count = 10;
        } else {
            array_count = Integer.parseInt(args[0]);
        }
        int[] arr = new int[array_count];
        for (int i = 0; i < array_count; i++) {
            arr[i] = (int) (Math.random() * 100) + 1;
        }
        System.out.print("생성된 데이터: ");
        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println("\n");
        double sum = 0;
        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
        }
        double arithmeticMean = sum / array_count;

        double logSum = 0;
        for (int i = 0; i < array_count; i++) {
            logSum += Math.log(arr[i]);
        }
        double geometricMean = Math.exp(logSum / array_count);

        double reciprocalSum = 0;
        for (int i = 0; i < array_count; i++) {
            reciprocalSum += 1.0 / arr[i];
        }
        double harmonicMean = array_count / reciprocalSum;

        int[] sortedArr = arr.clone(); 
        Arrays.sort(sortedArr);      

        double median;
        if (array_count % 2 == 1) {
            median = sortedArr[array_count / 2];
        } else {
            median = (sortedArr[array_count / 2 - 1] + sortedArr[array_count / 2]) / 2.0;
        }


        System.out.println("=== [평균 & 중앙값 계산 결과] ===");
        System.out.printf("1. 산술평균 (Arithmetic Mean) : %.4f\n", arithmeticMean);
        System.out.printf("2. 기하평균 (Geometric Mean)    : %.4f\n", geometricMean);
        System.out.printf("3. 조화평균 (Harmonic Mean)     : %.4f\n", harmonicMean);
        System.out.printf("4. 중앙값 (Median)             : %.4f\n", median);
    }
}
```
![Alt homework11](./homework11.jpg)
# OOP2026
### Homework13
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class calculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        while (true) {
            try {
                System.out.print("수식을 입력하세요 (예: 5 / 2 + 3 ) : ");
                String inputString = scanner.nextLine();
                
                if (inputString.trim().isEmpty()) continue;
                if (inputString.equalsIgnoreCase("exit")) break;

                String[] arrOfStr = inputString.split(" ");
                
                List<Double> numbers = new ArrayList<>();
                List<String> operators = new ArrayList<>();

                for (int i = 0; i < arrOfStr.length; i++) {
                    if (i % 2 == 0) {
                        numbers.add(Double.parseDouble(arrOfStr[i]));
                    } else {
                        operators.add(arrOfStr[i]);
                    }
                }

                for (int i = 0; i < operators.size(); i++) {
                    String op = operators.get(i);
                    if (op.equals("*") || op.equals("/")) {
                        double num1 = numbers.get(i);
                        double num2 = numbers.get(i + 1);
                        double res = 0;

                        if (op.equals("*")) {
                            res = num1 * num2;
                        } else {
                            if (num2 == 0) {
                                throw new ArithmeticException("0으로 나눌 수 없습니다.");
                            }
                            res = num1 / num2; 
                        }

                        numbers.set(i, res);
                        numbers.remove(i + 1);
                        operators.remove(i);
                        i--; 
                    }
                }

                double result = numbers.get(0);
                for (int i = 0; i < operators.size(); i++) {
                    String op = operators.get(i);
                    double nextNum = numbers.get(i + 1);

                    if (op.equals("+") || op.equals("#")) {
                        result += nextNum;
                    } else if (op.equals("-")) {
                        result -= nextNum;
                    }
                }

                if (result == (long) result) {
                    System.out.println("결과: " + (long) result);
                } else {
                    System.out.println("결과: " + result);
                }

            } catch (NumberFormatException e) {
                System.out.println("숫자 형식 오류가 발생했습니다. 올바른 숫자를 입력하세요.");
            } catch (ArithmeticException e) {
                System.out.println("연산 오류: " + e.getMessage());
            } catch (Exception e) {
                System.out.println("오류가 발생했습니다: " + e.getMessage());
            }
        }
        scanner.close();
    }
}

```
![Alt homework11](./homework13.jpg)
# OOP2026
### Homework14
```java
package homework;

import java.util.Arrays;

class Numbers {
	int num[];
	
	Numbers(int num[]) {
		this.num = num;
	}
	
	double getTotal() {
		double sum = 0;
		for(int i = 0; i < num.length; i++) sum += num[i];
		return sum;
	}
	
	double getArithmaticMean() {
		return getTotal() / num.length;
	}
	
	double getHarmonicMean() {
		double sum = 0;
		for(int i = 0; i < num.length; i++) {
			if(num[i] == 0) return 0.0; 
			sum += 1.0 / num[i];
		}
		if(sum == 0) return 0.0;
		return num.length / sum;
	}
	
	double getGeometricMean() {
		double sumLog = 0;
		for(int i = 0; i < num.length; i++) {
			if(num[i] <= 0) return 0.0; 
			sumLog += Math.log(num[i]);
		}
		return Math.exp(sumLog / num.length);
	}	
	
	int getMedian() {
		sorting(); 
		int mid = num.length / 2;
		if(num.length % 2 == 0) {
			return (num[mid - 1] + num[mid]) / 2;
		} else {
			return num[mid];
		}
	}
	
	void sorting() {
		Arrays.sort(num); 
	}
	
	void drawHistogram(int start, int end, int binCount, int scale) {
		int binSize = (end - start) / binCount;
		int[] bins = new int[binCount];

		for(int i = 0; i < num.length; i++) {
			int val = num[i];
			if(val >= start && val < end) {
				int index = (val - start) / binSize;
				if(index >= binCount) index = binCount - 1;
				bins[index]++;
			} else if(val == end) {
				bins[binCount - 1]++;
			}
		}

		System.out.println("\n--- [Histogram & Frequency Table] ---");
		for(int i = 0; i < binCount; i++) {
			int rangeStart = start + i * binSize;
			int rangeEnd = rangeStart + binSize;
			System.out.printf("[%3d ~ %3d) : %3d | ", rangeStart, rangeEnd, bins[i]);

			int stars = bins[i] / scale;
			for(int s = 0; s < stars; s++) {
				System.out.print("*");
			}
			System.out.println();
		}
	}
	
	void display() {
		System.out.printf("%3d :", num.length);		
		for(int i = 0; i < num.length; i++) 
			System.out.printf("%3d ", num[i]);
		System.out.println();
	}	
}

public class homework14 {
	public static void main(String[] args) {
		int size = 100;
		int data[] = new int[size];
		for(int i = 0; i < size; i++) 
			data[i] = (int)(Math.random() * 100);
		
		Numbers obj = new Numbers(data);
		obj.display();
		System.out.printf("Arithmetic Mean : %5.2f\n", obj.getArithmaticMean());
		System.out.printf("Geometric Mean  : %5.2f\n", obj.getGeometricMean());
		System.out.printf("Harmonic Mean   : %5.2f\n", obj.getHarmonicMean());
		System.out.printf("Median          : %3d\n", obj.getMedian());
		
		obj.drawHistogram(0, 100, 10, 1);
	}
}
```
![Alt homework11](./homework14.jpg)
# OOP2026
### Homework15
```java
package a2048project;

import java.util.Random;
import java.util.Scanner;

public class new2048 {
    private static final int SIZE = 4;
    private int[][] board;
    private int score;
    private Random random;

    public new2048() {
        board = new int[SIZE][SIZE];
        score = 0;
        random = new Random();
        spawnTile();
        spawnTile();
    }

    private void spawnTile() {
        int emptyCount = 0;
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) emptyCount++;
            }
        }
        if (emptyCount == 0) return;

        int target = random.nextInt(emptyCount);
        int count = 0;
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) {
                    if (count == target) {
                        board[r][c] = (random.nextInt(10) == 0) ? 4 : 2;
                        return;
                    }
                    count++;
                }
            }
        }
    }

    private int[] slideAndMerge(int[] row) {
        int[] newRow = new int[SIZE];
        int index = 0;

        for (int num : row) {
            if (num != 0) {
                newRow[index++] = num;
            }
        }

        // 2. 인접한 같은 숫자 병합
        for (int i = 0; i < SIZE - 1; i++) {
            if (newRow[i] != 0 && newRow[i] == newRow[i + 1]) {
                newRow[i] *= 2;
                score += newRow[i];
                newRow[i + 1] = 0;
            }
        }

        // 3. 병합 후 생긴 빈칸을 다시 왼쪽으로 밀착
        int[] finalRow = new int[SIZE];
        index = 0;
        for (int num : newRow) {
            if (num != 0) {
                finalRow[index++] = num;
            }
        }
        return finalRow;
    }

    private void rotateBoard() {
        int[][] rotated = new int[SIZE][SIZE];
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                rotated[c][SIZE - 1 - r] = board[r][c];
            }
        }
        board = rotated;
    }

    public boolean move(char direction) {
        int rotations = 0;
        switch (Character.toUpperCase(direction)) {
            case 'A': rotations = 0; break; // 왼쪽
            case 'S': rotations = 1; break; // 아래쪽
            case 'D': rotations = 2; break; // 오른쪽
            case 'W': rotations = 3; break; // 위쪽
            default: return false;
        }

        for (int i = 0; i < rotations; i++) rotateBoard();

        boolean moved = false;
        for (int r = 0; r < SIZE; r++) {
            int[] original = board[r].clone();
            int[] merged = slideAndMerge(board[r]);
            board[r] = merged;

            for (int c = 0; c < SIZE; c++) {
                if (original[c] != merged[c]) {
                    moved = true;
                }
            }
        }

        for (int i = 0; i < (4 - rotations) % 4; i++) rotateBoard();

        if (moved) {
            spawnTile();
        }
        return moved;
    }

    public boolean isGameOver() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) return false;
                if (r < SIZE - 1 && board[r][c] == board[r + 1][c]) return false;
                if (c < SIZE - 1 && board[r][c] == board[r][c + 1]) return false;
            }
        }
        return true;
    }

    public boolean hasWon() {
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 2048) return true;
            }
        }
        return false;
    }

    public void printBoard() {
        System.out.println("\n=============================");
        System.out.println(" SCORE: " + score);
        System.out.println("=============================");
        for (int r = 0; r < SIZE; r++) {
            for (int c = 0; c < SIZE; c++) {
                if (board[r][c] == 0) {
                    System.out.printf("%6s", ".");
                } else {
                    System.out.printf("%6d", board[r][c]);
                }
            }
            System.out.println("\n");
        }
        System.out.println("-----------------------------");
        System.out.print("조작 [W:위, A:왼쪽, S:아래, D:오른쪽, Q:종료] > ");
    }

    public static void main(String[] args) {
        new2048 game = new new2048();
        Scanner scanner = new Scanner(System.in);
        boolean wonAnnounced = false;

        System.out.println("=== 콘솔 2048 게임을 시작합니다! ===");

        while (true) {
            game.printBoard();
            String input = scanner.nextLine().trim();
            if (input.isEmpty()) continue;

            char cmd = Character.toUpperCase(input.charAt(0));
            if (cmd == 'Q') {
                System.out.println("게임을 종료합니다. 최종 점수: " + game.score);
                break;
            }

            if (cmd != 'W' && cmd != 'A' && cmd != 'S' && cmd != 'D') {
                System.out.println("잘못된 입력입니다. W, A, S, D 중 하나를 입력해주세요.");
                continue;
            }

            boolean moved = game.move(cmd);
            if (!moved) {
                System.out.println("그 방향으로는 움직일 수 없습니다!");
            }

            if (!wonAnnounced && game.hasWon()) {
                game.printBoard();
                System.out.println("축하합니다! 2048 타일을 완성했습니다! (계속 플레이 가능)");
                wonAnnounced = true;
            }

            if (game.isGameOver()) {
                game.printBoard();
                System.out.println("더 이상 움직일 수 없습니다. GAME OVER! 최종 점수: " + game.score);
                break;
            }
        }
        scanner.close();
    }
}
```
![Alt homework11](./homework15.jpg)
