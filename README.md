#include <stdio.h>

#define N 3   // 矩陣大小，可自行修改

void print_matrix(const char *name, int M[N][N]) {
    printf("%s:\n", name);
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            printf("%4d ", M[i][j]);
        }
        printf("\n");
    }
}

void zero_matrix(int M[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            M[i][j] = 0;
}

// 高效能矩陣乘法（i-k-j）
void matmul_ikj(int A[N][N], int B[N][N], int C[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int k = 0; k < N; k++) {
            int temp = A[i][k];
            for (int j = 0; j < N; j++) {
                C[i][j] += temp * B[k][j];
            }
        }
    }
}

// 一般 i-j-k 實作（用於驗證）
void matmul_ijk(int A[N][N], int B[N][N], int C[N][N]) {
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            for (int k = 0; k < N; k++) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
}

int equal_matrix(int X[N][N], int Y[N][N]) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            if (X[i][j] != Y[i][j]) return 0;
    return 1;
}

int main() {
    int A[N][N] = {
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    int B[N][N] = {
        {9, 8, 7},
        {6, 5, 4},
        {3, 2, 1}
    };

    int C[N][N];
    int D[N][N]; // 用於驗證的結果

    zero_matrix(C);
    zero_matrix(D);

    matmul_ikj(A, B, C);   // 高效能版本
    matmul_ijk(A, B, D);   // 一般版本（驗證用）

    print_matrix("Matrix A", A);
    print_matrix("Matrix B", B);
    print_matrix("Result C (i-k-j)", C);
    print_matrix("Result D (i-j-k)", D);

    if (equal_matrix(C, D))
        printf("Verification: OK — C == D\n");
    else
        printf("Verification: MISMATCH!\n");

    return 0;
}
