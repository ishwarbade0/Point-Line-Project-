#include <iostream>
#include <cmath>
using namespace std;

class Point_Line {
public:
    static void Distance(double x1, double y1, double x2, double y2) {
        double distance = sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
        cout << "\nDistance Between points is : " << distance << endl;
    }

    static void Mid_point(double x1, double y1, double x2, double y2) {
        cout << "\nMidpoint of these points is : (" << (x1 + x2) / 2.0 << ", " << (y1 + y2) / 2.0 << ")" << endl;
    }

    static void Slope_of_Line(double x1, double y1, double x2, double y2) {
        int slope = (y2 - y1) / (x2 - x1);
        if (x2 - x1 == 0) 
            cout << "\nSlope of line is :  Undefined (vertical line)" << endl;
        else if (slope ==0)
         cout<<"\nSlope of Line is : 0 \n The Line Is Horizontal to X axis."<< endl;
        else
            cout << "\nSlope of line is : " << slope << endl;
    }
};
int main() {

    cout << "\n--- Point & Line Geometry ---\n";

    int choice;
    do{
    cout<< "\n ==== Main Menu ===\n ";
    cout << "\n1. Distance between Two Points\n2. Midpoint of Line\n3. Slope of Line\n0. Exit from Tool\n";
    cout << "Enter your choice: ";
    cin >> choice;
    switch (choice)
    {
    case 1:{
    double x1, y1, x2, y2;
    cout << "Enter the Value of (x1): ";
    cin >> x1 ;
    cout << "Enter the Value of (y1): ";
     cin >> y1 ;
     cout << "Enter the Value of (x2): ";
     cin >> x2 ;
     cout << "Enter the Value of (y2): ";
     cin >> y2 ;
    Point_Line::Distance(x1, y1, x2, y2);   
    break;
    }
    case 2:{
    double x1, y1, x2, y2;
    cout << "Enter the Value of (x1): ";
    cin >> x1 ;
    cout << "Enter the Value of (y1): ";
     cin >> y1 ;
     cout << "Enter the Value of (x2): ";
     cin >> x2 ;
     cout << "Enter the Value of (y2): ";
     cin >> y2 ;
    Point_Line::Mid_point(x1, y1, x2, y2);   
    break;
    }
    case 3:{
    double x1, y1, x2, y2;
    cout << "Enter the Value of (x1): ";
    cin >> x1 ;
    cout << "Enter the Value of (y1): ";
     cin >> y1 ;
     cout << "Enter the Value of (x2): ";
     cin >> x2 ;
     cout << "Enter the Value of (y2): ";
     cin >> y2 ;
    Point_Line::Slope_of_Line(x1, y1, x2, y2);   
    break;
    }
    
    case 0:
        cout << "Exiting the Tool....." << endl;
         break;
     default:
    cout << "===  Invalid choice!!!  OR  Please Enter Correct Choice ===" << endl;
        }
    } while(choice != 0);

    return 0;
}


    
     
    
            
