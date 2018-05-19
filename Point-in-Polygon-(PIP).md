# Point in Polygon Problem & Algorithms

## Introduction
A point in a polygon is just that a point that is within a polygon. The Problem and what this page will try to describe is answering if a point is actually inside the polygon in question mathematically. There are several ways to determine if a point is within a polygon. This document will heavily reference another page: [PIP Algorithms.](http://geomalgorithms.com/a03-_inclusion.html) The article references two main algorithms for solving this kind of problem. One is the **Crossing Number Method** and the second is the **Winding Number Method**, of which we use a modified version of the later. This section requires a knowledge of basic vector algebra and trigonometry.

## The Method
A Point is considered within a polygon if and only if the sum of the winding number is **NOT** equal to zero

	int sum{0};
	for (const auto& line : geolines)
	{
		// Loop constants
		const basic_vector l0_l1{line}; // vector from v0 to v1 of the geoline
		bool in_arc{ false };

		// if the line is an arc then test to see if the point is within the arc segments zone of influence
		if (line.get_bulge() != entities::geoline::bulge_null)
			in_arc = is_within_arc(line[0], v, line[1], line.get_angle());
		if (line[0].y > v.y && line[1].y > v.y && !in_arc) // Line is above
			continue;
		if (line[0].y < v.y && line[1].y < v.y && !in_arc) // Line is below
			continue;
		if (line[0].x < v.x && line[1].x < v.x && !in_arc) // Line is to the right
			continue;
		if (in_arc && line.get_bulge() < 0)
			continue;

		// Vectors
		const basic_vector l0_v{ line[0], v };
		const double l0_l1_x_l0_v{ basic_vector::cross_product(l0_l1, l0_v).z() };

		const basic_vector x_unit_vector{1, 0, 0}; // Unit vector in the x direction
		const double x_unit_vector_cross_l0_l1{basic_vector::cross_product(x_unit_vector, l0_l1).z()};

		if (l0_l1_x_l0_v*x_unit_vector_cross_l0_l1 < 0 && !in_arc && line.get_bulge() < 0)
			continue;
		
		if (x_unit_vector_cross_l0_l1 < 0) // downcrossing
			sum -= 1;
		else        // upcrossing
			sum += 1;
	}
	return sum;
}

Above is the implementation in this code base as of V0.7.1. 

![Winding Number Example](https://github.com/rena0157/dxflib-/blob/master/Wiki/Winding%20Number%20Example%201.png?raw=true)

The Winding Number is a sum that is added to as the algorithm traverses around a polygon. The traverse around the polygon is set in the direction of the vectors in the above image. Let's go around this polygon and assert that P0 is within the Polygon V and P1 is not within the Polygon V. 

## Example P0
Segments are only considered in the rest of the algorithm if they are to the left and within the path of a infinite line that extends form the point in question to infinity, in this example I have labeled this line Ux. 

#### Segment V0 - V1
Starting at the segment V0 & V1 we can rule that this segment will not influence the winding number because it is below the line Ux. This logic in the code is implemented as `if (V0.y < P.y && V1.y < P.y)`. **Sum = 0**

#### Segment V1- V2
This segment is where things get interesting. The line Ux will intersect the segment so we can calculate the winding number for this segment. To calculate the winding number for this segment we shall first create a vector that extends from V1 to V2. Then we take the cross product between the vector Ux and the segment vector. If the z magnitdue of the resultant vector of the cross product is greater than zero the segment is an *upcrossing* and 1 is add to the overall sum. If the resultant vector is less than zero it is a *downcrossing* and 1 is negated to the overall sum. Since we can anticipate the sign of a cross product using the **Right Hand Rule** we can see that the cross product of the vector Ux and the segment vector will yield a positive resultant vector in the z direction. **Sum = 0 + 1**

#### Segment V2 - V3
This segment is **above** the line Ux and therefor ignored from the algorithm. **Sum = 0 + 1 + 0**

#### Segment V3 - V4
This segment does **cross the line** Ux and therefor a cross product will be calculate. Using the right hand rule we can see that this resultant vector will be negative and therefor the line segment is a *downcrossing*. **Sum = 0 + 1 + 0 - 1**

#### Segment V4 - V5
This segment is **below** the line Ux and therefor is ignored from the rest of the algorithm. **Sum = 0**

#### Segment V5 - V6
This segment does intersect with the line Ux and therefore we need to calculate the cross-product. Using the right hand rule we can predict that the resultant vector will be positive. This means that the segment is an *upcrossing*. **Sum = 1**

#### Segment V6 - V7
This segment is **above** the line Ux and therefor is ignored from the rest of the algorithm. **Sum = 1**

#### Segment V7 - V0
This segment is to the **right** of the point P0 and therefor is ignored from the rest of the algorithm. **Sum = 1**

#### Conclusion
We can conclude that the point P0 is within the polygon because `Sum != 0`. 
  
