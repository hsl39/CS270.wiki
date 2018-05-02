// ConsoleApplication3.cpp : Defines the entry point for the console application.
//

#include "stdafx.h"
#include <list>
#include <iostream>
#include <stdio.h>
#include <stdlib.h>

using namespace std;

typedef struct CELL *LIST;
struct CELL {
	int element;
	LIST next;
	
};


LIST MergeSort(LIST list, int &count);
LIST merge(LIST list1, LIST list2);
LIST split(LIST list);
LIST countdownto1(int size);
LIST MakeList(int numbers);
void PrintList(LIST list);
LIST question1List1();
LIST question1List2();
LIST question2List();
void incrementCount();

int main()
{
	LIST a = question1List1();
	LIST b = question1List2();
	LIST c = question2List();
	
	cout << "List 1 is: ";
	PrintList(a);
	cout << "\n";
	cout << "List 2 is: ";
	PrintList(b);
	cout << "\n";

	LIST list = merge(a, b);
	PrintList(list);

	cout << "\n";
	cout << "List to MergeSort: ";
	PrintList(c);
	int count = 0;
	LIST list2 = MergeSort(c, count);
	cout << "\n# of Calls: " << count << "\n";
	
	

	//Simple condition to keep console open
	return 0;
}


void PrintList(LIST list)
{
	while (list != NULL) {
		cout << list->element << " ";
		list = list->next;
	}
}
LIST MergeSort(LIST list, int &count)
{
	count++;
	LIST SecondList;
	if (list == NULL) return NULL;
	else if (list->next == NULL) return list;
	else {
		cout << " \n";
		SecondList = split(list);
		PrintList(SecondList);
		cout << " :  ";
		PrintList(list);
		return merge(MergeSort(list, count), MergeSort(SecondList, count));
	}
}

LIST merge(LIST list1, LIST list2)
{
	if (list1 == NULL) return list2;
	else if (list2 == NULL) return list1;
	else if (list1->element <= list2->element) {
		list1->next = merge(list1->next, list2);
		return list1;
	}
	else {
		list2->next = merge(list1, list2->next);
		return list2;
	}
}

LIST split(LIST list)
{
	LIST pSecondCell;

	if (list == NULL) return NULL;
	else if (list->next == NULL) return NULL;
	else {
		pSecondCell = list->next;
		list->next = pSecondCell->next;
		pSecondCell->next = split(pSecondCell->next);
		return pSecondCell;
	}
}

LIST question1List1() {

	LIST a = (LIST)malloc(sizeof(struct CELL));
	LIST b = (LIST)malloc(sizeof(struct CELL));
	LIST c = (LIST)malloc(sizeof(struct CELL));

	a->element = 0;
	a->next = b;
	b->element = 2;
	b->next = c;
	c->element = 4;
	c->next = NULL;

	return a;
}

LIST question1List2() {
	LIST d = (LIST)malloc(sizeof(struct CELL));
	LIST e = (LIST)malloc(sizeof(struct CELL));
	LIST f = (LIST)malloc(sizeof(struct CELL));

	d->element = 1;
	d->next = e;
	e->element = 3;
	e->next = f;
	f->element = 5;
	f->next = NULL;

	return d;
}

LIST question2List() {

	LIST a = (LIST)malloc(sizeof(struct CELL));
	LIST b = (LIST)malloc(sizeof(struct CELL));
	LIST c = (LIST)malloc(sizeof(struct CELL));
	LIST d = (LIST)malloc(sizeof(struct CELL));
	LIST e = (LIST)malloc(sizeof(struct CELL));
	LIST f = (LIST)malloc(sizeof(struct CELL));
	LIST g = (LIST)malloc(sizeof(struct CELL));
	LIST h = (LIST)malloc(sizeof(struct CELL));

	a->element = 8;
	a->next = b;
	b->element = 7;
	b->next = c;
	c->element = 6;
	c->next = d;
	d->element = 5;
	d->next = e;
	e->element = 4;
	e->next = f;
	f->element = 3;
	f->next = g;
	g->element = 2;
	g->next = h;
	h->element = 1;
	h->next = NULL;

	return a;
	


}


