# abcde.

#include <iostream>
using namespace std;

int main() {
    string name;
    int age;
    string department;

    cout << "===== STUDENT INFORMATION =====" << endl;

    cout << "Enter your name: ";
    getline(cin, name);

    cout << "Enter your age: ";
    cin >> age;

    cin.ignore();

    cout << "Enter your department: ";
    getline(cin, department);

    cout << "\n----- STUDENT DETAILS -----" << endl;
    cout << "Name: " << name << endl;
    cout << "Age: " << age << endl;
    cout << "Department: " << department << endl;

    cout << "\nWelcome to the Student Information System!" << endl;

    return 0;
}
