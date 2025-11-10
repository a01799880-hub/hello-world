#include <iostream>
using namespace std;

int main() {
    int cal;
    cout << "Dame tu calificacion: ";
    cin >> cal;

    if (cal >= 70) {
        cout << "Aprobado" << endl;
    } else {
        cout << "Reprobado" << endl;
    }
    return 0;
}
