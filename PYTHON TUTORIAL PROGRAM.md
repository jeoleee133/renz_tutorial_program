
while True:

    try:

        print("|======= PRELIMS TO FINALS LESSON TUTORIAL ======|")
        print("| [1] PRELIMS LESSON TUTORIAL                    |")
        print("| [2] MIDTERMS LESSON TUTORIAL                   |")
        print("| [3] FINALS LESSON TUTORIAL                     |")
        print("| [4] EXIT                                       |")
        print("|================================================|")

        menu = int(input("\nEnter your choice: "))

        if menu == 1:
            print("\n|======= PRELIMS LESSON TUTORIAL =========|")
            print("|[1] INTRODUCING IN PROGRAMMING           |")
            print("|[2] PYTHON BASIC SYNTAX                  |")
            print("|[3] BASIC DATA TYPES IN PYTHON           |")
            print("|[4] ARITHMETIC OPERATORS AND EXPRESSIONS |")
            print("|[5] BASIC INPUT AND OUTPUT IN PYTHON     |")
            print("|[6] BACK TO MAIN MENU                    |")
            print("|=========================================|")

            lesson = int(input("\nEnter your lesson: "))

            if lesson == 1:
                print("\n============================================")
                print("======= INTRODUCING IN PROGRAMMING =========")
                print("============================================")

                print("\nWHAT IS PROGRAMMING?")
                print("A programming language is a special language that")
                print("computers understand and use to perform tasks.")

                print("\n============================================")
                print("COMMON PROGRAMMING LANGUAGES")
                print("============================================")
                print("PYTHON - Easy to learn and read.")
                print("C/C++ - High performance and efficient.")
                print("PHP - Used for web development.")
                print("JAVA - Platform-independent and widely used.")
                print("JavaScript - The language of the web.")
                print("RUBY - Known for simplicity and productivity.")

                print("\nPYTHON IS A WIDELY-USED PROGRAMMING LANGUAGE")
                print("THAT WAS CREATED BY GUIDO VAN ROSSUM IN 1991.")

            elif lesson == 2:
                print("\n=====================================")
                print("======= PYTHON BASIC SYNTAX =========")
                print("=====================================")

                print("\nSYNTAX REFERS TO THE SET OF RULES THAT TELLS US HOW TO")
                print("CORRECTLY WRITE A PROGRAM IN PYTHON.")

                print("\n============================================")
                print("! PYTHON IS CASE-SENSITIVE !")
                print("============================================")

                print("\n-- CORRECT --")
                print("name = 'John'")
                print("print(name)   <--> Print the value of name")

                print("\n-- WRONG --")
                print("name = 'John'")
                print("print(Name)   <--> Error! Name is not the same as name")

                print("\n============================================")
                print("! INDENTATION !")
                print("============================================")

                print("\n-- CORRECT --")
                print("age = 18       <--> Assign value to variable")
                print("if age >= 18:  <--> Check condition")
                print("    print('Adult') <--> Display the result")

                print("\n-- WRONG --")
                print("age = 18")
                print("if age >= 18:")
                print("print('Adult') <--> Not indented (outside the block)")

            elif lesson == 3:
                print("\n============================================")
                print("======= BASIC DATA TYPES IN PYTHON =========")
                print("============================================")

                print("\nVARIABLES, CONSTANTS, AND DATA TYPES IN PYTHON")

                print("\nWHAT IS A VARIABLE?")
                print("- A variable is a named storage location used to keep")
                print("  data in a program. The value of a variable can change")
                print("  while the program is running.")

                print("\nEXAMPLES: a, b, c, age, name")

                print("\n============================================")
                print("! VARIABLE NAMING RULES !")
                print("============================================")

                print("- A variable name must start with a letter")
                print("  or an underscore (_) character.")
                print("EXAMPLE: age = 20, _value = 20, total = 20")

                print("\n- A variable name cannot start with a number.")

                print("\n============================================")
                print("VARIABLE NAMING RULES:")
                print("Variable names are case-sensitive.")
                print("(age and AGE are two different variables.)")

                print("\n[GOOD] abc / ABC / ab23 / _abc")
                print("[BAD]  1bc / #abc / var.12 / ab cd / @value")

                print("\n============================================")
                print("ASSIGNING VALUES TO VARIABLES")
                print("============================================")

                print("In programming, we store data in variables.")
                print("We assign a value to a variable using the")
                print("= (assignment operator).")

                print("\n============================================")
                print("first_name = 'John'")

                print("\n============================================")
                print("first_name   --> VARIABLE NAME")
                print("'John'       --> VALUE")

                print("\nEXAMPLE OUTPUT:")
                print("school = 'Clark College'")
                print("print(school)")

                print("\n================")
                print("OUTPUT:")
                print("Clark College")

            elif lesson == 4:
                print("\n============================================")
                print("ARITHMETIC OPERATORS AND EXPRESSIONS")
                print("============================================\n")
                print("WHAT ARE ARITHMETIC OPERATORS?")
                print("-Arithmetic operators are symbols used to perform mathematical calculations on numbers."
                      "They work the same way as the operators used in everyday mathematics.\n")
                print("|===========================================================|")
                print("|OPERATOR    |      DESCRIPTION       |    EXAMPLE  | RESULT|")
                print("|   +        |      ADDITION          |    5 + 3    | 8     |")
                print("|   -        |      SUBTRACTION       |    10 - 4   | 6     |")
                print("|   *        |      MULTIPLICATION    |    7 * 2    | 14    |")
                print("|   /        |      DIVISION (float)  |    15 / 3   | 5.0   |")
                print("|  //        |      FLOOR DIVISION    |    17 // 3  | 5     |")
                print("|   %        |      MODULUS           |    10 % 3   | 1     |")
                print("|  **        |      ESPONENT          |    2 ** 2   | 8     |")
                print("|===========================================================|")
                print("\nEXPRESSIONS IN PYTHON")
                print("-Python follows the order of operations (PEMDAS)")


            elif lesson == 5:
                print("\n============================================")
                print("BASIC INPUT AND OUTPUT IN PYTHON")
                print("============================================")
                print("ACCEPTING USER INPUT")
                print("Purpose of input in programming Real-life analogies (e.g., asking for a user's name and responding)\n")
                print("Using input() function")
                print("Syntax: variable = input('Prompt message'")
                print("All input is string type by default")
                print("============================================")
                print("FORMATTING OUTPUT")
                print("Using comma , in print():")
                print("============================================")
                print("GETTING USER INPUT AND DISPLAYING OUTPUT\n")
                print("name = input('Enter your name: '")
                print("age = input('Enter your age: '")
                print("print('Name: ', name")
                print("print('Age: ', age")
                print("============================================")
                print("OUTPUT:")
                print("print('Name: ', name")
                print("print('Age: ', age")


            elif lesson == 6:
                print("\nReturning to the main menu...")
                continue

            else:
                print("\nInvalid lesson! Please choose from 1 to 6.")

        elif menu == 2:
            print("\n======= MIDTERMS LESSON TUTORIAL =======")
            print("[1] CONDITIONAL STATEMENTS IN PYTHON")
            print("[2] LOGICAL OPERATORS IN PYTHON")
            print("[3] BACK TO MAIN MENU")

            lesson = int(input("\nChoose a lesson: "))

            if lesson == 1:
                print("\n============================================")
                print("CONDITIONAL STATEMENTS IN PYTHON")
                print("============================================")

                print("\n============================================")
                print("CONDITIONAL STATEMENTS IN PYTHON")
                print("============================================")

                print("\nWHAT ARE CONDITIONAL STATEMENTS?")
                print("Conditional statements are used to make decisions")
                print("in a Python program based on certain conditions.")

                print("\nTYPES OF CONDITIONAL STATEMENTS")
                print("1. if statement")
                print("2. if-else statement")
                print("3. if-elif-else statement")

                print("\n============================================")
                print("1. IF STATEMENT")
                print("============================================")
                print("The if statement executes a block of code")
                print("only when its condition is True.")

                print("\nEXAMPLE:")
                print("age = 18")
                print("if age >= 18:")
                print("    print('You are eligible to vote.')")

                print("\nOUTPUT:")
                print("You are eligible to vote.")

                print("\n============================================")
                print("2. IF-ELSE STATEMENT")
                print("============================================")
                print("The if-else statement allows a program to choose")
                print("between two possible actions.")

                print("\nEXAMPLE:")
                print("age = 16")
                print("if age >= 18:")
                print("    print('You are an adult.')")
                print("else:")
                print("    print('You are a minor.')")

                print("\nOUTPUT:")
                print("You are a minor.")

                print("\n============================================")
                print("3. IF-ELIF-ELSE STATEMENT")
                print("============================================")
                print("The if-elif-else statement is used when there")
                print("are multiple conditions to check.")

                print("\nEXAMPLE:")
                print("grade = 85")
                print("if grade >= 90:")
                print("    print('Excellent!')")
                print("elif grade >= 75:")
                print("    print('Passed!')")
                print("else:")
                print("    print('Failed.')")

                print("\nOUTPUT:")
                print("Passed!")

            elif lesson == 2:
                print("\n============================================")
                print("LOGICAL OPERATORS IN PYTHON")
                print("============================================")

                print("\nWHAT ARE LOGICAL OPERATORS?")
                print("Logical operators are used to combine")
                print("two or more conditions.")
                print("They return either True or False.")

                print("\nTYPES OF LOGICAL OPERATORS")
                print("1. AND")
                print("2. OR")
                print("3. NOT")

                print("\n============================================")
                print("1. AND OPERATOR")
                print("============================================")
                print("The AND operator returns True only when")
                print("both conditions are True.")

                print("\nEXAMPLE:")
                print("age = 20")
                print("has_id = True")
                print("print(age >= 18 and has_id == True)")

                print("\nOUTPUT:")
                print("True")

                print("\n============================================")
                print("2. OR OPERATOR")
                print("============================================")
                print("The OR operator returns True when at least")
                print("one condition is True.")

                print("\nEXAMPLE:")
                print("age = 16")
                print("has_permission = True")
                print("print(age >= 18 or has_permission == True)")

                print("\nOUTPUT:")
                print("True")

                print("\n============================================")
                print("3. NOT OPERATOR")
                print("============================================")
                print("The NOT operator reverses the result")
                print("of a condition.")

                print("\nEXAMPLE:")
                print("is_raining = False")
                print("print(not is_raining)")

                print("\nOUTPUT:")
                print("True")

            elif lesson == 3:
                print("\nReturning to the main menu...")
                continue

            else:
                print("\nInvalid lesson! Please choose from 1 to 3.")

        elif menu == 3:
            print("\n|======= MIDTERMS LESSON TUTORIAL ======|")
            print("|[1] CONDITIONAL STATEMENTS IN PYTHON     |")
            print("|[2] LOGICAL OPERATORS IN PYTHON          |")
            print("|[3] BACK TO MAIN MENU                    |")
            print("|=========================================|")

            lesson = int(input("\nEnter your lesson: "))

            if lesson == 1:
                print("\n============================================")
                print("CONDITIONAL STATEMENTS IN PYTHON")
                print("============================================")

                print("\nWHAT ARE CONDITIONAL STATEMENTS?")
                print("Conditional statements are used to make decisions")
                print("in a Python program based on certain conditions.")

                print("\nTYPES OF CONDITIONAL STATEMENTS")
                print("1. if statement")
                print("2. if-else statement")
                print("3. if-elif-else statement")

                print("\n============================================")
                print("1. IF STATEMENT")
                print("============================================")
                print("The if statement executes a block of code")
                print("only when its condition is True.")

                print("\nEXAMPLE:")
                print("age = 18")
                print("if age >= 18:")
                print("    print('You are eligible to vote.')")

                print("\nOUTPUT:")
                print("You are eligible to vote.")

                print("\n============================================")
                print("2. IF-ELSE STATEMENT")
                print("============================================")
                print("The if-else statement allows a program to choose")
                print("between two possible actions.")

                print("\nEXAMPLE:")
                print("age = 16")
                print("if age >= 18:")
                print("    print('You are an adult.')")
                print("else:")
                print("    print('You are a minor.')")

                print("\nOUTPUT:")
                print("You are a minor.")

                print("\n============================================")
                print("3. IF-ELIF-ELSE STATEMENT")
                print("============================================")
                print("The if-elif-else statement is used when there")
                print("are multiple conditions to check.")

                print("\nEXAMPLE:")
                print("grade = 85")
                print("if grade >= 90:")
                print("    print('Excellent!')")
                print("elif grade >= 75:")
                print("    print('Passed!')")
                print("else:")
                print("    print('Failed.')")

                print("\nOUTPUT:")
                print("Passed!")

            elif lesson == 2:
                print("\n============================================")
                print("LOGICAL OPERATORS IN PYTHON")
                print("============================================")

                print("\nWHAT ARE LOGICAL OPERATORS?")
                print("Logical operators are used to combine")
                print("two or more conditions.")
                print("They return either True or False.")

                print("\nTYPES OF LOGICAL OPERATORS")
                print("1. AND")
                print("2. OR")
                print("3. NOT")

                print("\n============================================")
                print("1. AND OPERATOR")
                print("============================================")
                print("The AND operator returns True only when")
                print("both conditions are True.")

                print("\nEXAMPLE:")
                print("age = 20")
                print("has_id = True")
                print("print(age >= 18 and has_id == True)")

                print("\nOUTPUT:")
                print("True")

                print("\n============================================")
                print("2. OR OPERATOR")
                print("============================================")
                print("The OR operator returns True when at least")
                print("one condition is True.")

                print("\nEXAMPLE:")
                print("age = 16")
                print("has_permission = True")
                print("print(age >= 18 or has_permission == True)")

                print("\nOUTPUT:")
                print("True")

                print("\n============================================")
                print("3. NOT OPERATOR")
                print("============================================")
                print("The NOT operator reverses the result")
                print("of a condition.")

                print("\nEXAMPLE:")
                print("is_raining = False")
                print("print(not is_raining)")

                print("\nOUTPUT:")
                print("True")

            elif lesson == 3:
                print("\nReturning to the main menu...")
                continue

            else:
                print("\nInvalid lesson! Please choose from 1 to 3.")

        elif menu == 3:
            yorn = input("PROCEED? [YES][NO]: ").upper()

            if yorn == 'YES':

                print("\n|======= FINALS LESSON TUTORIAL =======    |")
                print("| INTRODUCTION TO ITERATION AND LOOPS        |")
                print("|============================================|")

                print("\nWHAT IS ITERATION?")
                print("Iteration is the process of repeating a set of")
                print("instructions multiple times in a program.")

                print("\nWHAT ARE LOOPS?")
                print("Loops are used to execute a block of code repeatedly")
                print("as long as a condition is met or for a specific number")
                print("of times.")

                print("\nTYPES OF LOOPS IN PYTHON")
                print("1. FOR LOOP")
                print("2. WHILE LOOP")

                print("\n============================================")
                print("1. FOR LOOP")
                print("============================================")
                print("A for loop is used to repeat a block of code")
                print("for each item in a sequence.")

                print("\nEXAMPLE:")
                print("for number in range(1, 6):")
                print("    print(number)")

                print("\nOUTPUT:")
                print("1")
                print("2")
                print("3")
                print("4")
                print("5")

                print("\n============================================")
                print("2. WHILE LOOP")
                print("============================================")
                print("A while loop repeats a block of code")
                print("as long as its condition is True.")

                print("\nEXAMPLE:")
                print("count = 1")
                print("while count <= 5:")
                print("    print(count)")
                print("    count += 1")

                print("\nOUTPUT:")
                print("1")
                print("2")
                print("3")
                print("4")
                print("5")

            elif yorn == 'NO':
                print("\nReturning to the main menu...")
                continue

            else:
                print("\nInvalid lesson! Please choose from 1 to 3.")

        elif menu == 5:
            print("\nTHANK YOU FOR USING THIS PROGRAM!")
            print("HAVE A NICE DAY!")
            break

        else:
            print("\nInvalid choice!")

    except ValueError:
        print("\nINVALID INPUT! PLEASE ENTER A NUMBER.")
