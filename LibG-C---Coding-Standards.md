&#32;

# Formatting

* Use spaces, not tabs, for indentation
* Indent each nesting level 4 characters

Right:
<pre>int main() {
    return 0;
}</pre>

Wrong:
<pre>int main() {
        return 0;
}</pre>

* If a namespace block encloses an entire source file, then definitions inside the namespace are not indented. If a namespace block encloses only part of a file, definitions inside it are indented.

* An opening brace appears on the same line as preceding code.

Right:
<pre>void foo() {
    for (int x = 0; x &#60; 10; ++x) {
        ...
    }
}</pre>

Wrong:
<pre>void foo()
{
    for (int x = 0; x &#60; 10; ++x)
    {
        ...
    }
}</pre>

* Write spaces around binary operators

Right:
<pre>a = x + y;
if (x == y) ...</pre>

Wrong:
<pre>a = x+y;
if (x==y) ...</pre>

* There should be no space between the `++` or `--` operator and a variable name.

Right:
<pre>++i;
x = j++;</pre>

Wrong:
<pre>++ i;
x = j ++;</pre>

* Unary operators such as `!` and `~` are not followed by a space.

Right:
<pre>left = !right;
stopped = !process.is_running();</pre>

Wrong:
<pre>left = ! right;
stopped = ! process.is_running();</pre>

* In an array access, there should be no space between the array name and the opening left bracket.

Right:
<pre>int i[10];
x = i[4];</pre>

Wrong:
<pre>int i [10];
x = i [4];</pre>

* Keywords such as `if`, `for`, and `while` are followed by a space, then a left parenthesis.

Right:
<pre>if (x == 4)
    return;</pre>

Wrong:
<pre>if(x == 4)
    return;

if( x == 4 )
    return;</pre>

* In a variable declaration, a single space appears between the type and variable name.

Right:
<pre>int count;
bool is_complete;
Window main_window;</pre>

Wrong:
<pre>int      count;
bool     is_complete;
Window   main_window;</pre>

* In a function call, function definition or function declaration there is no space between the function name and following left parenthesis.

Right:
<pre>int add(int a, int b) { ... }
int i = add(4, 5);</pre>

Wrong:
<pre>int add (int a, int b) { ... }
int i = add (4, 5);</pre>

* In a function call or declaration, no space appears after the left parenthesis or before the right parenthesis.

Right:
<pre>foo(x, y);
bar(z);
baz();</pre>

Wrong:
<pre>foo( x, y );
bar( z );
baz( );</pre>

* A brace preceding or following an `else` keyword appears on the same line as the `else`.

Right:
<pre>if (x == 4) {
    ...
} else {
    ...
}</pre>

Wrong:
<pre>if (x == 4) {
    ...
}
else ++y;

if (x == 4) {
    ...
} else
    ++y;

if (x == 4) {
    ...
}
else {
    ...
}</pre>

* If an `if` statement is followed by braces, the corresponding `else` statement should also be followed by braces, regardless of length

Right:
<pre>if (x == 4) {
    ++a;
    b = 2 * a;
} else {
    c = a + b;
}</pre>

Wrong:
<pre>if (x == 4) {
    ++a;
    b = 2 * a;
} else
    c = a + b;</pre>

* A brace preceding a catch keyword appears on the same line as the catch.

Right:
<pre>try {
    ...
} catch (Error e) {
    ...
}</pre>

* A value in a return statement is not parenthesized.

Right:
<pre>return x;
return a + b;</pre>

Wrong:
<pre>return (x);
return (a + b);</pre>

* If the body of an if, for, while or similar statement consists of a single statement, the statement may optionally be surrounded by braces.

<pre>if (x == 3)
    ++x;

if (x == 3) {
    ++x;
}</pre>

* The body of an if, for, while or similar statement shall be on the following line.

Right:
<pre>if (x == 4) {
    x++;
}</pre>

Wrong:
<pre>if (x == 4) ++x;</pre>

* In a single-line comment, the opening characters // should be preceded by one or more spaces, and should be followed by a single space.

<pre>int count;     // number of widgets in the conglomeration</pre>

Wrong:
<pre>int count;     //number of widgets in the conglomeration
int count;// number of widgets in the conglomeration</pre>

* A single blank line should appear between each pair of functions or methods.

* A single blank line should appear between a field declaration and a following constructor or method.

* A blank line after an opening brace or before a closing brace is discouraged. As an exception to this, a blank line is encouraged after the opening brace in a namespace statement, and also before its closing brace:

<pre>namespace city {

class House {
public:
    int xyz;
    ...
};

}</pre>

* Duplicate blank lines anywhere in a source file are discouraged.

# Naming

* Class names should start with a capital letter and have a capital letter for each new work. No underscores.

Right:
<pre>class BSplineSurface {
public:
    ...
};</pre>

Wrong:
<pre>class b_spline_surface {
public:
    ...
};</pre>

* Namespace names should be all lowercase, and as short as possible. Abbreviations are OK.

Right:
<pre> namespace ds { 
    ...
}</pre>

Wrong:
<pre>namespace DesignScript {
    ...
}</pre>

* Function names should be all lowercase, with underscores between words. This includes global functions and class member functions

Right:
<pre>class MyClass {
public:
    ...
    void do_something();
    int calculate_all_numbers();
};</pre>

Wrong:
<pre>class MyClass {
public:
    ...
    void DoSomething();
    void CalculateAllNumbers();
};</pre>

* Variable names are all lowercase, with underscores between words. Class member variables have trailing underscores. For instance: `my_exciting_local_variable` and `my_exciting_member_variable_`

Right:
<pre>string table_name;  // OK - uses underscore.
string tablename;   // OK - all lowercase.</pre>

Wrong:
<pre>string tableName;   // Bad - mixed case.</pre>

* Data members (also called instance variables or member variables) are lowercase with optional underscores like regular variable names, but always end with a trailing underscore. Do not prefix member variables with `m_`

Right:
<pre>class MyClass {
public:
    ...
private:
   string table_name_;  // OK - underscore at end.
   string tablename_;   // OK.
};</pre>

Wrong:
<pre>class MyClass {
public:
    ...
private:
   string table_name;  // No underscore at end.
   string m_tablename;   // Wrong convention
};</pre>

* Accessors and mutators (get and set functions) should match the name of the variable they are getting and setting. This shows an excerpt of a class whose instance variable is `num_entries_`.

<pre>class MyClass {
public:
    ...
    int num_entries() const { return num_entries_; }
    void set_num_entries(int num_entries) { num_entries_ = num_entries; }
private:
    int num_entries_;
};</pre>

* In variable names, we discourage several-character abbreviations; it's usually preferable to use a full word.

Right:
<pre>Window window;</pre>

Discouraged:
<pre>Window win;</pre>

* Single-character variable names (e.g. `w`) are allowed for local variables only.

* Give as descriptive a name as possible, within reason. Do not worry about saving horizontal space as it is far more important to make your code immediately understandable by a new reader. Examples of well-chosen names:

Right:
<pre>int num_errors;                  // Good.
int num_completed_connections;   // Good.</pre>

Wrong:
<pre>int n;                           // Bad - meaningless.
int nerr;                        // Bad - ambiguous abbreviation.
int n_comp_conns;                // Bad - ambiguous abbreviation.</pre>

* Do not use abbreviations unless they are extremely well known outside your project.  

Right:
<pre>int num_dns_connections;  // Most people know what "DNS" stands for.
int price_count_reader;   // OK, price count. Makes sense.</pre>

Wrong:
<pre>int wgc_connections;  // Only your group knows what this stands for.
int pc_reader;        // Lots of things can be abbreviated "pc".</pre>

* Never abbreviate by leaving out letters:

Right:
<pre>int error_count;</pre>

Wrong:
<pre>int error_cnt;</pre>

# File Names

* Files should be named after the primary class contained inside, if any.

* Names should be all lowercase, with no spaces, underscores, or capitalization between words

* Source files (`.cpp`) should be prefixed by their namespace, separated by an underscore. Subsequent namespaces should use additional underscores. Header files (`.h`) shouldn't contain any namespace prefix.

Right:
<pre>maininterface.h
point.h
ds_point.cpp
ds_bsplinesurface.cpp
windowmanager.h
viewer_ui_windowmanager.cpp</pre>

Wrong:
<pre>
MainInterface.h            // BAD: uses capital leters
ds_point.h                 // BAD: prefixes a header file with namespace
bsplinesurface.cpp         // BAD: source file doesn't include namespace prefix
vieweruiwindowmanager.cpp  // BAD: doesn't separate with underscores</pre>

# Structure

* Try hard to keep lines under 80 characters in length (You can configure Visual Studio to display a margin at 80 characters; that may help you follow this convention). This is a soft limit: if you can drastically improve readability by extending the line several characters, do so. Consider 90 characters an absolute hard stop. 

Right:  
(the first line is 83 characters long, but it improves readability to let this slip)
<pre>    if (!check(SMI_QUERY::is_planar(1, edges, dimension, plane_origin, plane_dir)))
        throw std::runtime_error("Unable to determine if curve is planar");</pre>

Discouraged:  
(this adheres to the rules, but makes code less readable)
<pre>    if (!check(SMI_QUERY::is_planar(1, edges, dimension, plane_origin, 
        plane_dir)))
        throw std::runtime_error("Unable to determine if curve is planar");</pre>


**Exception**: if a comment line contains an example command or a literal URL longer than 80 characters, that line may be longer than 80 characters for ease of cut and paste.  
**Exception**: an `#include` statement with a long path may exceed 80 columns. Try to avoid situations where this becomes necessary.  

* Non-ASCII characters should be rare, and must use UTF-8 formatting.

Right:
<pre>int date = manana;</pre>

Wrong:
<pre>int date = mañana;</pre>

* Comments are encouraged for code whose purpose is not obvious, if there are memory management obligations, or other "gotchyas." Comments which do not add any new information are discouraged

Right:
<pre>// allocate vertex buffer. the caller **must** free this object
int* make_buffer();

// gets the parameter range of the surface. note that this is an **approximate** range
std::pair&lt;double, double&gt; param_range();</pre>

Discouraged:
<pre>// this functions returns an int with with value of 4
int return_four() {
    return 4;
}

// Parameters:
//   start_point: A point which represents the start of the line
//   end_point: A point which represents the end of the line
// Output:
//   A newly-made line
Line make_new_line(Point start_point, Point end_point) {
    ...
}

// this function unlocks the mutex
void unlock_mutex() {
    // unlock the mutex
    mutex_.unlock();
    // the mutex is now unlocked
}</pre>

* A comment which indicates a code cleanup task should look like this:
<pre>// TODO: Make this function thread-safe.</pre>

* Checking in commented-out code is strongly discouraged.

# C++ Specifics

* Use `#pragma once` instead of `#define` guards

### Names and Order of Includes

* Use standard order for readability and to avoid hidden dependencies: C library, C++ library, other libraries' `.h`, your project's `.h`.

### Doing Work in Constructors

* Avoid doing complex initialization in constructors (in particular, initialization that can fail or that requires virtual method calls). Use a method called `init` to do any work after object construction.

Right:
<pre>class MyClass {
public:
    MyClass() {
    }

    void init() {
        // this function call throws an exception if it fails
        ASM::setup_asm();
    }
};</pre>

Wrong:
<pre>class MyClass {
public:
    MyClass() {
        // this function call throws an exception if it fails
        ASM::setup_asm();
    }
};</pre>

### C++11

* Use `std::shared_ptr`s whenever possible. Forward declare them in a namespace's `types.h` file whenever possible.

### Boost

* Use of boost is strongly encouraged

### Exceptions

* Use of exceptions are encouraged. However, do not throw exceptions out of the external C interface under any circumstances.

# References

Much of this guide is based off of the following documents:

* [Google's C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml)

* [Yorba's Coding Conventions](http://redmine.yorba.org/projects/yorba/wiki/CodingConventions)