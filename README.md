# -10.2
<img width="860" height="120" alt="image" src="https://github.com/user-attachments/assets/d02bbb8d-4db1-44b8-bb71-34485a40be88" />
<img width="222" height="51" alt="image" src="https://github.com/user-attachments/assets/b2f9a655-1733-433a-8889-7858393e3c0b" />
#include <iostream>
#include <cmath>
#include <locale>

using namespace std;

double sumCosSeries(double x) {
    double S = 0.0;
    for (int k = 1; k <= 12; k++) {
        S += cos(k * x) / k;
    }
    return S;
}

int main() {
    setlocale(LC_ALL, "uk_UA.UTF-8");

    double x;

    cout << "Введіть x (у радіанах): ";
    cin >> x;

    cout << "S(x) = " << sumCosSeries(x) << endl;

    return 0;
}
<img width="1272" height="644" alt="image" src="https://github.com/user-attachments/assets/976d7600-2aa9-4e9d-909b-324d931a9984" />
<img width="1357" height="683" alt="image" src="https://github.com/user-attachments/assets/89b491d8-e635-42da-9f7e-15bcff21f4d9" />
<img width="790" height="1569" alt="image" src="https://github.com/user-attachments/assets/ed70f260-f710-4a37-a9e9-ca20a0b05ecd" />
<img width="1300" height="1779" alt="image" src="https://github.com/user-attachments/assets/495d4a4c-4fd0-4124-a13f-de390a1d1f5f" />

