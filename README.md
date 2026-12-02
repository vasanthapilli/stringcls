# stringcls#include <iostream>
using namespace std;

class String
{
    char *str;

public:

    // 1. Default Constructor
    String()
    {
        str = new char[1];
        str[0] = '\0';
    }

    // 2. Parameterized Constructor
    String(const char *s)
    {
        int i = 0;

        while (s[i] != '\0')
            i++;

        str = new char[i + 1];

        for (int j = 0; j <= i; j++)
            str[j] = s[j];
    }

    // 3. Copy Constructor
    String(const String &s)
    {
        int i = 0;

        while (s.str[i] != '\0')
            i++;

        str = new char[i + 1];

        for (int j = 0; j <= i; j++)
            str[j] = s.str[j];
    }

    // Destructor
    ~String()
    {
        delete[] str;
    }

    // 4. Assignment Operator
    String& operator=(const String &s)
    {
        if (this != &s)
        {
            delete[] str;

            int i = 0;
            while (s.str[i] != '\0')
                i++;

            str = new char[i + 1];

            for (int j = 0; j <= i; j++)
                str[j] = s.str[j];
        }

        return *this;
    }

    // 5. Addition Operator
    String operator+(const String &s)
    {
        int i = 0, j = 0;

        while (str[i] != '\0')
            i++;

        while (s.str[j] != '\0')
            j++;

        char *temp = new char[i + j + 1];

        for (int k = 0; k < i; k++)
            temp[k] = str[k];

        for (int k = 0; k < j; k++)
            temp[i + k] = s.str[k];

        temp[i + j] = '\0';

        String result(temp);
        delete[] temp;

        return result;
    }

    // 6. Subscript Operator
    char& operator[](int index)
    {
        return str[index];
    }

    // 7. Output Operator
    friend ostream& operator<<(ostream &out, const String &s)
    {
        out << s.str;
        return out;
    }

    // 8. Input Operator
    friend istream& operator>>(istream &in, String &s)
    {
        char temp[500];
        in >> temp;

        int i = 0;
        while (temp[i] != '\0')
            i++;

        delete[] s.str;
        s.str = new char[i + 1];

        for (int j = 0; j <= i; j++)
            s.str[j] = temp[j];

        return in;
    }

    // Comparison Operators
    friend bool operator==(const String &, const String &);
    friend bool operator!=(const String &, const String &);
    friend bool operator>(const String &, const String &);
    friend bool operator<(const String &, const String &);
    friend bool operator>=(const String &, const String &);
    friend bool operator<=(const String &, const String &);

    // Friend String Functions
    friend int strcmp(const String &, const String &);
    friend int strncmp(const String &, const String &, int);

    friend String& strcpy(String &, const String &);
    friend String& strncpy(String &, const String &, int);

    friend String& strcat(String &, const String &);
    friend String& strncat(String &, const String &, int);

    friend String& strrev(String &);
    friend String& strupr(String &);
    friend String& strlwr(String &);

    friend char* strchr(String &, char);
    friend char* strrchr(String &, char);
    friend char* strstr(String &, const char *);

    friend int strlen(const String &);
};


// Comparison Function
int strcmp(const String &a, const String &b)
{
    int i = 0;

    while (a.str[i] == b.str[i] && a.str[i] != '\0')
        i++;

    return a.str[i] - b.str[i];
}

int strncmp(const String &a, const String &b, int n)
{
    for (int i = 0; i < n; i++)
    {
        if (a.str[i] != b.str[i])
            return a.str[i] - b.str[i];

        if (a.str[i] == '\0')
            return 0;
    }

    return 0;
}

bool operator==(const String &a, const String &b)
{
    return strcmp(a, b) == 0;
}

bool operator!=(const String &a, const String &b)
{
    return strcmp(a, b) != 0;
}

bool operator>(const String &a, const String &b)
{
    return strcmp(a, b) > 0;
}

bool operator<(const String &a, const String &b)
{
    return strcmp(a, b) < 0;
}

bool operator>=(const String &a, const String &b)
{
    return strcmp(a, b) >= 0;
}

bool operator<=(const String &a, const String &b)
{
    return strcmp(a, b) <= 0;
}


// 1. strcpy()
String& strcpy(String &a, const String &b)
{
    a = b;
    return a;
}

// 2. strncpy()
String& strncpy(String &a, const String &b, int n)
{
    char *temp = new char[n + 1];

    int i = 0;

    while (i < n && b.str[i] != '\0')
    {
        temp[i] = b.str[i];
        i++;
    }

    temp[i] = '\0';

    String result(temp);
    a = result;

    delete[] temp;
    return a;
}

// 3. strcat()
String& strcat(String &a, const String &b)
{
    String result = a + b;
    a = result;
    return a;
}

// 4. strncat()
String& strncat(String &a, const String &b, int n)
{
    char *temp = new char[n + 1];

    int i = 0;

    while (i < n && b.str[i] != '\0')
    {
        temp[i] = b.str[i];
        i++;
    }

    temp[i] = '\0';

    String result(temp);
    String combined = a + result;

    a = combined;

    delete[] temp;
    return a;
}

// 5. strrev()
String& strrev(String &a)
{
    int len = 0;

    while (a.str[len] != '\0')
        len++;

    for (int i = 0; i < len / 2; i++)
    {
        char temp = a.str[i];
        a.str[i] = a.str[len - i - 1];
        a.str[len - i - 1] = temp;
    }

    return a;
}

// 6. strupr()
String& strupr(String &a)
{
    for (int i = 0; a.str[i] != '\0'; i++)
    {
        if (a.str[i] >= 'a' && a.str[i] <= 'z')
            a.str[i] = a.str[i] - 32;
    }

    return a;
}

// 7. strlwr()
String& strlwr(String &a)
{
    for (int i = 0; a.str[i] != '\0'; i++)
    {
        if (a.str[i] >= 'A' && a.str[i] <= 'Z')
            a.str[i] = a.str[i] + 32;
    }

    return a;
}

// 8. strchr()
char* strchr(String &a, char ch)
{
    for (int i = 0; ; i++)
    {
        if (a.str[i] == ch)
            return &a.str[i];

        if (a.str[i] == '\0')
            return NULL;
    }
}

// 9. strrchr()
char* strrchr(String &a, char ch)
{
    char *result = NULL;

    for (int i = 0; ; i++)
    {
        if (a.str[i] == ch)
            result = &a.str[i];

        if (a.str[i] == '\0')
            return result;
    }
}

// 10. strstr()
char* strstr(String &a, const char *sub)
{
    if (sub[0] == '\0')
        return a.str;

    for (int i = 0; a.str[i] != '\0'; i++)
    {
        int j = 0;

        while (sub[j] != '\0' &&
               a.str[i + j] == sub[j])
            j++;

        if (sub[j] == '\0')
            return &a.str[i];
    }

    return NULL;
}

// 11. strlen()
int strlen(const String &a)
{
    int i = 0;

    while (a.str[i] != '\0')
        i++;

    return i;
}


// MAIN FUNCTION
int main()
{
    String s1, s2, s3;

    cout << "Enter first string: ";
    cin >> s1;

    cout << "Enter second string: ";
    cin >> s2;

    cout << "\n--- Constructors ---\n";

    String s4;
    String s5("Hello");

    cout << "Default: " << s4 << endl;
    cout << "Parameterized: " << s5 << endl;

    String s6(s1);
    cout << "Copy constructor: " << s6 << endl;

    s3 = s2;
    cout << "Assignment: " << s3 << endl;

    cout << "\n--- Operators ---\n";

    s3 = s1 + s2;
    cout << "Addition: " << s3 << endl;

    cout << "First character: " << s1[0] << endl;

    cout << (s1 == s2) << endl;
    cout << (s1 != s2) << endl;
    cout << (s1 > s2) << endl;
    cout << (s1 < s2) << endl;
    cout << (s1 >= s2) << endl;
    cout << (s1 <= s2) << endl;

    cout << "\n--- Friend Functions ---\n";

    String a("Hello");
    String b("World");
    String c;

    strcpy(c, a);
    cout << "strcpy: " << c << endl;

    strncpy(c, b, 3);
    cout << "strncpy: " << c << endl;

    strcpy(c, a);
    strcat(c, b);
    cout << "strcat: " << c << endl;

    strcpy(c, a);
    strncat(c, b, 3);
    cout << "strncat: " << c << endl;

    strcpy(c, a);
    strrev(c);
    cout << "strrev: " << c << endl;

    strcpy(c, a);
    strupr(c);
    cout << "strupr: " << c << endl;

    strcpy(c, a);
    strlwr(c);
    cout << "strlwr: " << c << endl;

    cout << "strcmp: " << strcmp(a, b) << endl;
    cout << "strncmp: " << strncmp(a, b, 2) << endl;

    strcpy(c, a);

    char *p = strchr(c, 'l');
    cout << "strchr: " << (p ? p : "Not found") << endl;

    p = strrchr(c, 'l');
    cout << "strrchr: " << (p ? p : "Not found") << endl;

    p = strstr(c, "ll");
    cout << "strstr: " << (p ? p : "Not found") << endl;

    cout << "strlen: " << strlen(a) << endl;

    return 0;
}
