# BÀI TẬP: SẮP XẾP MẢNG SỐ NGUYÊN TĂNG DẦN

## 1. Xác định Input và Output

- **Input:** Một mảng gồm n số nguyên.
- **Output:** Mảng sau khi được sắp xếp theo thứ tự tăng dần.

Ví dụ:

Mảng ban đầu: `5 1 1 2 0 0`

Mảng sau khi sắp xếp: `0 0 1 1 2 5`

## 2. Xác định giải thuật

Bài này sử dụng thuật toán Heap Sort (sắp xếp vun đống).

Ý tưởng:
- Đầu tiên tạo một Max Heap từ mảng ban đầu.
- Đưa phần tử lớn nhất về cuối mảng.
- Giảm kích thước Heap và tiếp tục sắp xếp.
- Lặp lại cho đến khi mảng được sắp xếp hoàn chỉnh.

Lý do chọn:
- Thời gian chạy khá tốt.
- Không cần tạo thêm một mảng phụ lớn.
- Có thể sắp xếp trực tiếp trên mảng ban đầu.

## 3. Mã giả

```text
HeapSort(A):
    n = độ dài mảng

    Tạo Max Heap từ mảng A

    Lặp i từ n-1 về 1:
        Hoán đổi A[0] với A[i]
        Giảm kích thước Heap
        Gọi Heapify để điều chỉnh Heap

Heapify(A, n, i):
    largest = i
    left = 2*i + 1
    right = 2*i + 2

    Nếu left < n và A[left] > A[largest]:
        largest = left

    Nếu right < n và A[right] > A[largest]:
        largest = right

    Nếu largest khác i:
        Hoán đổi A[i] với A[largest]
        Gọi lại Heapify
```

## 4. Demo với mảng có ít nhất 5 phần tử

Mảng ban đầu:

`[5, 1, 1, 2, 0, 0]`

Sau khi sắp xếp bằng Heap Sort:

`[0, 0, 1, 1, 2, 5]`

Kết quả: Mảng đã được sắp xếp theo thứ tự tăng dần.

## 5. Chương trình C#

```csharp
using System;

class Program
{
    static void Heapify(int[] a, int n, int i)
    {
        int largest = i;
        int left = 2 * i + 1;
        int right = 2 * i + 2;

        if (left < n && a[left] > a[largest])
        {
            largest = left;
        }

        if (right < n && a[right] > a[largest])
        {
            largest = right;
        }

        if (largest != i)
        {
            int temp = a[i];
            a[i] = a[largest];
            a[largest] = temp;

            Heapify(a, n, largest);
        }
    }

    static void HeapSort(int[] a)
    {
        int n = a.Length;

        // Tao Max Heap
        for (int i = n / 2 - 1; i >= 0; i--)
        {
            Heapify(a, n, i);
        }

        // Dua phan tu lon nhat ve cuoi mang
        for (int i = n - 1; i > 0; i--)
        {
            int temp = a[0];
            a[0] = a[i];
            a[i] = temp;

            Heapify(a, i, 0);
        }
    }

    static void Main()
    {
        int[] a = { 5, 1, 1, 2, 0, 0 };

        Console.WriteLine("Mang ban dau:");
        foreach (int x in a)
        {
            Console.Write(x + " ");
        }

        HeapSort(a);

        Console.WriteLine("\nMang sau khi sap xep:");
        foreach (int x in a)
        {
            Console.Write(x + " ");
        }
Console.ReadKey();
    }
}
```

## 6. Độ phức tạp thuật toán

- **Thời gian:** O(n log n).
- **Bộ nhớ phụ:** O(1) nếu xét theo cách triển khai Heap Sort tại chỗ thông thường với ngăn xếp đệ quy được tính riêng.

## 7. Kết luận

Qua bài này, em đã tìm hiểu và áp dụng thuật toán Heap Sort để sắp xếp một mảng số nguyên theo thứ tự tăng dần.

Thuật toán giúp sắp xếp dữ liệu khá nhanh và không cần sử dụng thêm mảng phụ.
