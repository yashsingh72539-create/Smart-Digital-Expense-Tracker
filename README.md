// smart Digital Expense Tracker with Budget Prediction
// BCA I Semester - Lab Sheet 09
// Language: C++ (C++11 or later)

#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <iomanip>
#include <sstream>
#include <limits>
#include <ctime>
#include <algorithm>
using namespace std;

struct Expense {
    int id;
    string date;        // Format: YYYY-MM-DD
    string category;
    double amount;
    string description;
};

vector<Expense> expenses;
double monthlyBudget = 0.0;
string currentUser;

// Remove the pipe character because it is used as a file separator.
string cleanText(string value) {
    replace(value.begin(), value.end(), '|', '/');
    return value;
}

string currentDate() {
    time_t now = time(0);
    tm *local = localtime(&now);
    char buffer[11];
    strftime(buffer, sizeof(buffer), "%Y-%m-%d", local);
    return string(buffer);
}

int nextId() {
    int highest = 0;
    for (const auto &e : expenses)
        highest = max(highest, e.id);
    return highest + 1;
}

string expenseFile() {
    return currentUser + "_expenses.txt";
}

string budgetFile() {
    return currentUser + "_budget.txt";
}

void saveExpenses() {
    ofstream file(expenseFile().c_str());
    for (const auto &e : expenses)
        file << e.id << '|' << e.date << '|' << e.category << '|'
             << fixed << setprecision(2) << e.amount << '|'
             << cleanText(e.description) << '\n';
}

void loadExpenses() {
    expenses.clear();
    ifstream file(expenseFile().c_str());
    string line;
    while (getline(file, line)) {
        stringstream ss(line);
        string part;
        Expense e;
        try {
            if (!getline(ss, part, '|')) continue;
            e.id = stoi(part);
            if (!getline(ss, e.date, '|')) continue;
            if (!getline(ss, e.category, '|')) continue;
            if (!getline(ss, part, '|')) continue;
            e.amount = stod(part);
            getline(ss, e.description);
            expenses.push_back(e);
        } catch (...) {
            // Ignore an incomplete or incorrectly formatted record.
        }
    }
}

void saveBudget() {
    ofstream file(budgetFile().c_str());
    file << fixed << setprecision(2) << monthlyBudget;
}

void loadBudget() {
    ifstream file(budgetFile().c_str());
    if (!(file >> monthlyBudget)) monthlyBudget = 0.0;
}

bool registerUser() {
    string username, password;
    cout << "Create username (no spaces): ";
    cin >> username;
    cout << "Create password (no spaces): ";
    cin >> password;

    ifstream check((username + "_account.txt").c_str());
    if (check.good()) {
        cout << "Username already exists. Please log in.\n";
        return false;
    }

    ofstream file((username + "_account.txt").c_str());
    if (!file) {
        cout << "Could not create account file.\n";
        return false;
    }
    file << password;
    cout << "Registration successful. Please log in.\n";
    return true;
}

bool loginUser() {
    string username, password, savedPassword;
    cout << "Username: ";
    cin >> username;
    cout << "Password: ";
    cin >> password;

    ifstream file((username + "_account.txt").c_str());
    if (!(file >> savedPassword) || savedPassword != password) {
        cout << "Invalid username or password.\n";
        return false;
    }
    currentUser = username;
    loadExpenses();
    loadBudget();
    cout << "Login successful. Welcome, " << currentUser << "!\n";
    return true;
}

void showExpenses() {
    if (expenses.empty()) {
        cout << "No expenses recorded yet.\n";
        return;
    }
    cout << "\n" << left << setw(6) << "ID" << setw(13) << "Date"
         << setw(16) << "Category" << right << setw(12) << "Amount"
         << "   Description\n";
    cout << string(75, '-') << '\n';
    for (const auto &e : expenses) {
        cout << left << setw(6) << e.id << setw(13) << e.date
             << setw(16) << e.category << right << setw(12)
             << fixed << setprecision(2) << e.amount
             << "   " << e.description << '\n';
    }
}

void addExpense() {
    Expense e;
    e.id = nextId();
    cout << "Date (YYYY-MM-DD, or 0 for today): ";
    cin >> e.date;
    if (e.date == "0") e.date = currentDate();

    cout << "Category (e.g. Food, Travel, Books): ";
    cin >> ws;
    getline(cin, e.category);
    cout << "Amount (Rs.): ";
    while (!(cin >> e.amount) || e.amount <= 0) {
        cout << "Enter a valid amount greater than zero: ";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
    cout << "Short description: ";
    cin >> ws;
    getline(cin, e.description);

    e.category = cleanText(e.category);
    e.description = cleanText(e.description);
    expenses.push_back(e);
    saveExpenses();
    cout << "Expense added successfully. ID = " << e.id << '\n';
}

void categoryReport() {
    if (expenses.empty()) {
        cout << "No expenses available.\n";
        return;
    }
    vector<pair<string, double> > totals;
    for (const auto &e : expenses) {
        auto it = find_if(totals.begin(), totals.end(),
            [&](const pair<string,double> &p) { return p.first == e.category; });
        if (it == totals.end()) totals.push_back(make_pair(e.category, e.amount));
        else it->second += e.amount;
    }
    cout << "\nCategory-wise Expense\n";
    for (const auto &p : totals)
        cout << left << setw(20) << p.first << "Rs. "
             << fixed << setprecision(2) << p.second << '\n';
}

void monthlyReport() {
    string month;
    cout << "Enter month (YYYY-MM): ";
    cin >> month;
    double total = 0.0;
    cout << "\nExpenses for " << month << "\n";
    for (const auto &e : expenses) {
        if (e.date.size() >= 7 && e.date.substr(0, 7) == month) {
            cout << e.date << " | " << e.category << " | Rs. "
                 << fixed << setprecision(2) << e.amount << " | "
                 << e.description << '\n';
            total += e.amount;
        }
    }
    cout << "Monthly total: Rs. " << fixed << setprecision(2) << total << '\n';
    if (monthlyBudget > 0)
        cout << "Budget remaining: Rs. " << monthlyBudget - total << '\n';
}

void setBudget() {
    cout << "Enter monthly budget (Rs.): ";
    while (!(cin >> monthlyBudget) || monthlyBudget <= 0) {
        cout << "Enter a valid budget greater than zero: ";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
    saveBudget();
    cout << "Budget saved successfully.\n";
}

void budgetWarning() {
    if (monthlyBudget <= 0) {
        cout << "Please set your monthly budget first.\n";
        return;
    }
    string month = currentDate().substr(0, 7);
    double spent = 0.0;
    for (const auto &e : expenses)
        if (e.date.size() >= 7 && e.date.substr(0, 7) == month)
            spent += e.amount;

    double remaining = monthlyBudget - spent;
    cout << "This month's spending: Rs. " << fixed << setprecision(2) << spent
         << " / Rs. " << monthlyBudget << '\n';
    if (remaining < 0)
        cout << "WARNING: Budget exceeded by Rs. " << -remaining << '\n';
    else if (spent >= monthlyBudget * 0.80)
        cout << "Warning: You have used at least 80% of your budget.\n";
    else
        cout << "You are within your budget. Remaining: Rs. " << remaining << '\n';
}

void predictExpense() {
    string month = currentDate().substr(0, 7);
    double spent = 0.0;
    for (const auto &e : expenses)
        if (e.date.size() >= 7 && e.date.substr(0, 7) == month)
            spent += e.amount;

    time_t now = time(0);
    tm *local = localtime(&now);
    int day = local->tm_mday;
    int daysInMonth = 31;
    int year = local->tm_year + 1900;
    int m = local->tm_mon + 1;
    if (m == 4 || m == 6 || m == 9 || m == 11) daysInMonth = 30;
    else if (m == 2) {
        bool leap = (year % 400 == 0) || (year % 4 == 0 && year % 100 != 0);
        daysInMonth = leap ? 29 : 28;
    }

    double prediction = (day > 0) ? (spent / day) * daysInMonth : 0.0;
    cout << "Spending so far this month: Rs. " << fixed << setprecision(2) << spent << '\n';
    cout << "Estimated total by month-end: Rs. " << prediction << '\n';
    if (monthlyBudget > 0) {
        if (prediction > monthlyBudget)
            cout << "Prediction: You may exceed your budget by Rs. "
                 << prediction - monthlyBudget << ".\n";
        else
            cout << "Prediction: You are likely to stay within your budget.\n";
    } else {
        cout << "Set a budget to compare the prediction with your limit.\n";
    }
}

void searchExpense() {
    string key;
    cout << "Enter a date, category, or word from description: ";
    cin >> ws;
    getline(cin, key);
    bool found = false;
    for (const auto &e : expenses) {
        if (e.date.find(key) != string::npos ||
            e.category.find(key) != string::npos ||
            e.description.find(key) != string::npos) {
            cout << "ID: " << e.id << " | " << e.date << " | " << e.category
                 << " | Rs. " << e.amount << " | " << e.description << '\n';
            found = true;
        }
    }
    if (!found) cout << "No matching expense found.\n";
}

void deleteExpense() {
    int id;
    cout << "Enter expense ID to delete: ";
    cin >> id;
    auto oldSize = expenses.size();
    expenses.erase(remove_if(expenses.begin(), expenses.end(),
        [&](const Expense &e) { return e.id == id; }), expenses.end());
    if (expenses.size() == oldSize) cout << "Expense ID not found.\n";
    else {
        saveExpenses();
        cout << "Expense deleted successfully.\n";
    }
}

void expenseMenu() {
    int choice;
    do {
        cout << "\n===== SMART DIGITAL EXPENSE TRACKER =====\n"
             << "1. Add Daily Expense\n"
             << "2. View Expense History\n"
             << "3. Category-wise Expense\n"
             << "4. Monthly Expense Report\n"
             << "5. Set Monthly Budget\n"
             << "6. Budget Warning\n"
             << "7. Expense Prediction\n"
             << "8. Search Expense\n"
             << "9. Delete Expense\n"
             << "10. Save Data\n"
             << "0. Logout\n"
             << "Enter choice: ";
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Please enter a number.\n";
            continue;
        }
        switch (choice) {
            case 1: addExpense(); break;
            case 2: showExpenses(); break;
            case 3: categoryReport(); break;
            case 4: monthlyReport(); break;
            case 5: setBudget(); break;
            case 6: budgetWarning(); break;
            case 7: predictExpense(); break;
            case 8: searchExpense(); break;
            case 9: deleteExpense(); break;
            case 10: saveExpenses(); saveBudget(); cout << "Data saved.\n"; break;
            case 0: saveExpenses(); saveBudget(); cout << "Logged out.\n"; break;
            default: cout << "Invalid choice. Try again.\n";
        }
    } while (choice != 0);
}

int main() {
    int choice;
    cout << "===== SMART DIGITAL EXPENSE TRACKER =====\n";
    do {
        cout << "\n1. Register\n2. Login\n0. Exit\nEnter choice: ";
        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Please enter a number.\n";
            continue;
        }
        if (choice == 1) registerUser();
        else if (choice == 2) {
            if (loginUser()) expenseMenu();
        } else if (choice != 0) cout << "Invalid choice.\n";
    } while (choice != 0);

    cout << "Thank you for using the Expense Tracker.\n";
    return 0;
}
