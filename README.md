# EX.NO:5-Develop a program to create a simple calculator using android studio.
## AIM : 
To design and develop a Stylish Scientific Calculator Android Application using Android Studio with Java and XML. The application performs basic arithmetic operations and scientific calculations such as trigonometric functions, logarithms, square roots, powers, and factorials through a user-friendly graphical interface.
### Developed By : Vikaskumar M
### Register Number : 212224220122 
## EQUIPMENTS REQUIRED : 
Android Studio
## PROCEDURE :
1. Open Android Studio and create a new project.
2. Select Empty Views Activity and choose Java as the programming language.
3. Set the application name as Scientific Calculator.
4. Open the activity_main.xml file and design the calculator interface using LinearLayout and GridLayout.
5. Customize the user interface with a dark background, rounded buttons, attractive colors, and a stylish display.
6. Create different button styles for numbers, scientific functions, operators, and the equal button.
7. Open MainActivity.java and initialize the TextView and Button components.
8. Implement the onButtonClick() method to handle user interactions.
9. Write Java methods to perform arithmetic and scientific calculations.
10. Implement an expression parser to evaluate mathematical expressions.
11. Connect all calculator buttons to the Java click-handling method.
12. Run the application using an Android emulator or a physical Android device.
13. Test the calculator with different mathematical expressions and verify the results.

## PROGRAM : 
## MainActivity.java
```java
package com.example.exp_05;

import android.os.Bundle;
import android.widget.Button;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;
import java.text.DecimalFormat;

public class MainActivity extends AppCompatActivity {

    TextView tvExpression, tvResult;
    String expression = "";
    boolean calculated = false;

    int[] buttonIds = {
            R.id.btn0, R.id.btn1, R.id.btn2, R.id.btn3,
            R.id.btn4, R.id.btn5, R.id.btn6, R.id.btn7,
            R.id.btn8, R.id.btn9, R.id.btn00, R.id.btnDot,
            R.id.btnAdd, R.id.btnSubtract, R.id.btnMultiply,
            R.id.btnDivide, R.id.btnPercent
    };

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvExpression = findViewById(R.id.tvExpression);
        tvResult = findViewById(R.id.tvResult);

        for (int id : buttonIds) {
            Button button = findViewById(id);

            button.setOnClickListener(v ->
                    addValue(button.getText().toString())
            );
        }

        findViewById(R.id.btnAC).setOnClickListener(v -> {
            expression = "";
            calculated = false;
            tvExpression.setText("");
            tvResult.setText("0");
        });

        findViewById(R.id.btnDel).setOnClickListener(v -> {
            if (!expression.isEmpty()) {
                expression = expression.substring(
                        0, expression.length() - 1);
                calculated = false;
                updateDisplay();
            }
        });

        findViewById(R.id.btnEqual).setOnClickListener(v -> calculate());
    }

    void addValue(String value) {

        if (calculated && !isOperator(value) && !value.equals("%")) {
            expression = "";
        }

        calculated = false;

        String last = expression.isEmpty() ? "" :
                expression.substring(expression.length() - 1);

        if (isOperator(value)) {

            if (expression.isEmpty()) {
                if (value.equals("−")) expression = "-";
                updateDisplay();
                return;
            }

            if (isOperator(last)) {
                expression = expression.substring(
                        0, expression.length() - 1);
            }
        }

        if (value.equals(".")) {
            String[] parts = expression.split("[+−×÷*/%]");
            String current = parts.length == 0 ? "" :
                    parts[parts.length - 1];

            if (current.contains(".")) return;

            if (current.isEmpty()) expression += "0";
        }

        expression += value;
        updateDisplay();
    }

    boolean isOperator(String s) {
        return s.equals("+") || s.equals("−") ||
                s.equals("×") || s.equals("÷");
    }

    void updateDisplay() {
        tvResult.setText(expression.isEmpty() ? "0" : expression);
        tvExpression.setText("");
    }

    void calculate() {

        if (expression.isEmpty()) return;

        try {
            double answer = new Parser(expression).parse();

            if (Double.isNaN(answer) ||
                    Double.isInfinite(answer)) {
                throw new ArithmeticException();
            }

            tvExpression.setText(expression + " =");

            DecimalFormat df = new DecimalFormat("0.##########");
            tvResult.setText(df.format(answer));

            expression = df.format(answer);
            calculated = true;

        } catch (Exception e) {
            tvResult.setText("Error");
            expression = "";
            calculated = false;
        }
    }

    // Expression parser with operator precedence
    static class Parser {

        String s;
        int pos = 0;

        Parser(String expression) {
            s = expression.replace("×", "*")
                    .replace("÷", "/")
                    .replace("−", "-");
        }

        double parse() {
            double result = addition();

            if (pos != s.length()) {
                throw new RuntimeException("Invalid expression");
            }

            return result;
        }

        double addition() {
            double x = multiplication();

            while (pos < s.length()) {
                char op = s.charAt(pos);

                if (op != '+' && op != '-') break;

                pos++;
                double y = multiplication();

                x = op == '+' ? x + y : x - y;
            }

            return x;
        }

        double multiplication() {
            double x = number();

            while (pos < s.length()) {
                char op = s.charAt(pos);

                if (op == '%') {
                    pos++;
                    x = x / 100.0;
                }
                else if (op == '*' || op == '/') {
                    pos++;
                    double y = number();

                    if (op == '/' && y == 0) {
                        throw new ArithmeticException();
                    }

                    x = op == '*' ? x * y : x / y;
                }
                else {
                    break;
                }
            }

            return x;
        }

        double number() {

            if (pos < s.length() && s.charAt(pos) == '-') {
                pos++;
                return -number();
            }

            int start = pos;

            while (pos < s.length() &&
                    (Character.isDigit(s.charAt(pos)) ||
                            s.charAt(pos) == '.')) {
                pos++;
            }

            if (start == pos) {
                throw new RuntimeException("Invalid number");
            }

            return Double.parseDouble(s.substring(start, pos));
        }
    }
}


```
## activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#151515"
    android:padding="16dp">

    <!-- Calculator Header -->
    <TextView
        android:layout_width="match_parent"
        android:layout_height="55dp"
        android:text="CALCULATOR"
        android:textColor="#FFFFFF"
        android:textSize="20sp"
        android:textStyle="bold"
        android:gravity="center_vertical"
        android:paddingStart="10dp"/>

    <!-- Display Screen -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:orientation="vertical"
        android:gravity="bottom|end"
        android:padding="16dp">

        <TextView
            android:id="@+id/tvExpression"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text=""
            android:textColor="#AAAAAA"
            android:textSize="25sp"
            android:gravity="end"
            android:maxLines="2"/>

        <TextView
            android:id="@+id/tvResult"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="0"
            android:textColor="#FFFFFF"
            android:textSize="55sp"
            android:textStyle="bold"
            android:gravity="end"
            android:maxLines="1"
            android:layout_marginTop="15dp"/>

    </LinearLayout>

    <!-- Calculator Buttons -->

    <!-- Row 1 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="65dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btnAC"
            style="@style/CalcButton"
            android:text="AC"
            android:backgroundTint="#A83F3F"/>

        <Button
            android:id="@+id/btnDel"
            style="@style/CalcButton"
            android:backgroundTint="#555555"
            android:text="DEL"
            android:textSize="20sp" />

        <Button
            android:id="@+id/btnPercent"
            style="@style/CalcButton"
            android:text="%"
            android:backgroundTint="#555555"/>

        <Button
            android:id="@+id/btnDivide"
            style="@style/CalcButton"
            android:text="÷"
            android:backgroundTint="#FF9800"/>

    </LinearLayout>

    <!-- Row 2 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="65dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btn7"
            style="@style/CalcButton"
            android:text="7"/>

        <Button
            android:id="@+id/btn8"
            style="@style/CalcButton"
            android:text="8"/>

        <Button
            android:id="@+id/btn9"
            style="@style/CalcButton"
            android:text="9"/>

        <Button
            android:id="@+id/btnMultiply"
            style="@style/CalcButton"
            android:text="×"
            android:backgroundTint="#FF9800"/>

    </LinearLayout>

    <!-- Row 3 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="65dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btn4"
            style="@style/CalcButton"
            android:text="4"/>

        <Button
            android:id="@+id/btn5"
            style="@style/CalcButton"
            android:text="5"/>

        <Button
            android:id="@+id/btn6"
            style="@style/CalcButton"
            android:text="6"/>

        <Button
            android:id="@+id/btnSubtract"
            style="@style/CalcButton"
            android:text="−"
            android:backgroundTint="#FF9800"/>

    </LinearLayout>

    <!-- Row 4 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="65dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btn1"
            style="@style/CalcButton"
            android:text="1"/>

        <Button
            android:id="@+id/btn2"
            style="@style/CalcButton"
            android:text="2"/>

        <Button
            android:id="@+id/btn3"
            style="@style/CalcButton"
            android:text="3"/>

        <Button
            android:id="@+id/btnAdd"
            style="@style/CalcButton"
            android:text="+"
            android:backgroundTint="#FF9800"/>

    </LinearLayout>

    <!-- Row 5 -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="65dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/btn00"
            style="@style/CalcButton"
            android:text="00"/>

        <Button
            android:id="@+id/btn0"
            style="@style/CalcButton"
            android:text="0"/>

        <Button
            android:id="@+id/btnDot"
            style="@style/CalcButton"
            android:text="."/>

        <Button
            android:id="@+id/btnEqual"
            style="@style/CalcButton"
            android:text="="
            android:backgroundTint="#4CAF50"/>

    </LinearLayout>

</LinearLayout>


```
## styles.xml
```xml
<resources>

    <style name="CalcButton">
        <item name="android:layout_width">0dp</item>
        <item name="android:layout_height">match_parent</item>
        <item name="android:layout_weight">1</item>
        <item name="android:layout_margin">5dp</item>
        <item name="android:textSize">23sp</item>
        <item name="android:textColor">#FFFFFF</item>
        <item name="android:textStyle">bold</item>
        <item name="android:backgroundTint">#333333</item>
        <item name="android:minWidth">0dp</item>
        <item name="android:minHeight">0dp</item>
        <item name="android:insetTop">0dp</item>
        <item name="android:insetBottom">0dp</item>
    </style>

</resources>

```
## OUTPUT : 
<img width="1281" height="689" alt="Screenshot 2026-12-01 185923" src="https://github.com/user-attachments/assets/f13cce20-2a54-485c-8874-a85a5af71d80" />
<img width="288" height="590" alt="image" src="https://github.com/user-attachments/assets/9ce3b29d-ad8b-4e13-a034-abf08a77242c" />
<img width="292" height="585" alt="image" src="https://github.com/user-attachments/assets/bf3eb9ae-42e1-48fc-9cd2-0c52ef8247f3" />


## RESULT :
Thus, the Stylish Scientific Calculator Android Application was successfully designed and developed using Java and XML in Android Studio. The application performs basic arithmetic and scientific operations with an attractive user interface and provides accurate results for valid mathematical expressions.
