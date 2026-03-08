# Student-Management-System
A console base student management system in C++ using file handling.
#include<iostream>
#include<fstream>
#include<cstdio>
using namespace std;

class Student
{
    int roll;
    char name[50];
    char course[50];

public:

    void input()
    {
        cout<<"Enter Roll Number: ";
        cin>>roll;

        cout<<"Enter Name: ";
        cin>>name;

        cout<<"Enter Course: ";
        cin>>course;
    }

    void display()
    {
        cout<<"\nRoll Number: "<<roll;
        cout<<"\nName: "<<name;
        cout<<"\nCourse: "<<course;
        cout<<"\n----------------------";
    }

    int getRoll()
    {
        return roll;
    }
};

void addStudent()
{
    Student s;
    ofstream file("student.dat", ios::binary | ios::app);

    s.input();
    file.write((char*)&s,sizeof(s));

    file.close();
}

void displayStudent()
{
    Student s;
    ifstream file("student.dat", ios::binary);

    while(file.read((char*)&s,sizeof(s)))
    {
        s.display();
    }

    file.close();
}

void searchStudent()
{
    Student s;
    int r,found=0;

    cout<<"Enter roll number to search: ";
    cin>>r;

    ifstream file("student.dat", ios::binary);

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.getRoll()==r)
        {
            s.display();
            found=1;
        }
    }

    if(found==0)
    cout<<"\nRecord not found";

    file.close();
}

void updateStudent()
{
    Student s;
    int r,found=0;

    cout<<"Enter roll number to update: ";
    cin>>r;

    fstream file("student.dat", ios::binary | ios::in | ios::out);

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.getRoll()==r)
        {
            cout<<"\nEnter new details:\n";
            s.input();

            file.seekp(-sizeof(s), ios::cur);
            file.write((char*)&s,sizeof(s));

            found=1;
        }
    }

    if(found==0)
    cout<<"\nRecord not found";

    file.close();
}

void deleteStudent()
{
    Student s;
    int r;

    cout<<"Enter roll number to delete: ";
    cin>>r;

    ifstream file("student.dat", ios::binary);
    ofstream temp("temp.dat", ios::binary);

    while(file.read((char*)&s,sizeof(s)))
    {
        if(s.getRoll()!=r)
        temp.write((char*)&s,sizeof(s));
    }

    file.close();
    temp.close();

    remove("student.dat");
    rename("temp.dat","student.dat");
}

int main()
{
    int ch;

    while(true)
    {
        cout<<"\n\n===== Student Management System =====\n";
        cout<<"1. Add Student\n";
        cout<<"2. Display Students\n";
        cout<<"3. Search Student\n";
        cout<<"4. Update Student\n";
        cout<<"5. Delete Student\n";
        cout<<"6. Exit\n";

        cout<<"Enter choice: ";
        cin>>ch;

        switch(ch)
        {
            case 1: addStudent(); break;
            case 2: displayStudent(); break;
            case 3: searchStudent(); break;
            case 4: updateStudent(); break;
            case 5: deleteStudent(); break;
            case 6: return 0;
            default: cout<<"Invalid choice";
        }
    }
}
Student Management System Code.
