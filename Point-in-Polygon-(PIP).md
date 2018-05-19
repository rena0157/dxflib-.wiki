# Point in Polygon Problem & Algorithms

## Introduction
A point in a polygon is just that a point that is within a polygon. The Problem and what this page will try to describe is answering if a point is actually inside the polygon in question mathematically. There are several ways to determine if a point is within a polygon. This document will heavily reference another page: [PIP Algorithms.](http://geomalgorithms.com/a03-_inclusion.html) The article references two main algorithms for solving this kind of problem. One is the **Crossing Number Method** and the second is the **Winding Number Method**, of which we use a modified version of the later. This section requires a knowledge of basic vector algebra and trigonometry.

## The Method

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

Above is the implementation in this code base as of V0.7.1. We will reference this code many times

