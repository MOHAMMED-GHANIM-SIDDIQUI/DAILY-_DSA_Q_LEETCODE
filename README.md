<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/dsa-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/dsa-light.svg" width="100%" alt="LeetCode solutions. Notes and solutions from my daily practice."></picture>

# LeetCode Solutions and Notes

My notes and solutions from daily LeetCode practice, organised by topic. There are 510+ solutions documented here so far, in Python and C++. My full practice history is on my [LeetCode profile](https://leetcode.com/u/MOHAMMED-GHANIM-SIDDIQUI/).

Each problem has its own Markdown file with:

- the problem link, difficulty and tags
- my first idea and the approach I used
- the code, with a dry run on an example
- time and space complexity
- edge cases and related problems

The code in each note is what I submitted on LeetCode. The written explanation around it is prepared with AI help.

I use these notes for revision, so they focus on how I reached the solution and what to remember for similar problems.

## Structure

```text
DAILY-_DSA_Q_LEETCODE/
│
├── README.md
├── CLAUDE.md
├── arrays-and-hashing/   (56 problems)
├── two-pointers/   (19 problems)
├── sliding-window/   (31 problems)
├── stack-and-queue/   (13 problems)
├── binary-search/   (24 problems)
├── linked-list/   (7 problems)
├── trees/   (18 problems)
├── trie/   (4 problems)
├── heap/   (13 problems)
├── intervals/   (5 problems)
├── greedy/   (57 problems)
├── backtracking/   (6 problems)
├── graphs/   (23 problems)
├── union-find/   (11 problems)
├── dynamic-programming/   (66 problems)
├── bit-manipulation/   (22 problems)
├── math-and-geometry/   (62 problems)
├── strings/   (42 problems)
├── matrix/   (28 problems)
├── design/   (9 problems)
```

## Topics

[Arrays & Hashing (56)](#arrays-hashing) · [Two Pointers (19)](#two-pointers) · [Sliding Window (31)](#sliding-window) · [Stack & Queue (13)](#stack-queue) · [Binary Search (24)](#binary-search) · [Linked List (7)](#linked-list) · [Trees (18)](#trees) · [Trie (4)](#trie) · [Heap / Priority Queue (13)](#heap-priority-queue) · [Intervals (5)](#intervals) · [Greedy (57)](#greedy) · [Backtracking (6)](#backtracking) · [Graphs (23)](#graphs) · [Union Find (11)](#union-find) · [Dynamic Programming (66)](#dynamic-programming) · [Bit Manipulation (22)](#bit-manipulation) · [Math & Geometry (62)](#math-geometry) · [Strings (42)](#strings) · [Matrix / Grid (28)](#matrix-grid) · [Design (9)](#design)

## Problem Index by Topic

### Arrays & Hashing

_56 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 594 | Longest Harmonious Subsequence | Easy | [View](./arrays-and-hashing/0594_longest_harmonious_subsequence.md) |
| 874 | Walking Robot Simulation | Medium | [View](./arrays-and-hashing/0874_walking_robot_simulation.md) |
| 961 | N-Repeated Element in Size 2N Array | Easy | [View](./arrays-and-hashing/0961_n_repeated_element_in_size_2n_array.md) |
| 1128 | Number of Equivalent Domino Pairs | Easy | [View](./arrays-and-hashing/1128_number_of_equivalent_domino_pairs.md) |
| 1200 | Minimum Absolute Difference | Easy | [View](./arrays-and-hashing/1200_minimum_absolute_difference.md) |
| 1331 | Rank Transform of an Array | Easy | [View](./arrays-and-hashing/1331_rank_transform_of_an_array.md) |
| 1394 | Find Lucky Integer in an Array | Easy | [View](./arrays-and-hashing/1394_find_lucky_integer_in_an_array.md) |
| 1437 | Check If All 1's Are at Least Length K Places Away | Easy | [View](./arrays-and-hashing/1437_check_if_all_1s_are_at_least_length_k_places_away.md) |
| 1464 | Maximum Product of Two Elements in an Array | Easy | [View](./arrays-and-hashing/1464_maximum_product_of_two_elements_in_an_array.md) |
| 1534 | Count Good Triplets | Easy | [View](./arrays-and-hashing/1534_count_good_triplets.md) |
| 1550 | Three Consecutive Odds | Easy | [View](./arrays-and-hashing/1550_three_consecutive_odds.md) |
| 1732 | Find the Highest Altitude | Easy | [View](./arrays-and-hashing/1732_find_the_highest_altitude.md) |
| 1752 | Check if Array Is Sorted and Rotated | Easy | [View](./arrays-and-hashing/1752_check_if_array_is_sorted_and_rotated.md) |
| 1848 | Minimum Distance to the Target Element | Easy | [View](./arrays-and-hashing/1848_minimum_distance_to_the_target_element.md) |
| 1920 | Build Array from Permutation | Easy | [View](./arrays-and-hashing/1920_build_array_from_permutation.md) |
| 2053 | Kth Distinct String in an Array | Easy | [View](./arrays-and-hashing/2053_kth_distinct_string_in_an_array.md) |
| 2094 | Finding 3-Digit Even Numbers | Easy | [View](./arrays-and-hashing/2094_finding_3_digit_even_numbers.md) |
| 2145 | Count the Hidden Sequences | Medium | [View](./arrays-and-hashing/2145_count_the_hidden_sequences.md) |
| 2176 | Count Equal and Divisible Pairs in an Array | Easy | [View](./arrays-and-hashing/2176_count_equal_and_divisible_pairs_in_an_array.md) |
| 2206 | Divide Array Into Equal Pairs | Easy | [View](./arrays-and-hashing/2206_divide_array_into_equal_pairs.md) |
| 2210 | Count Hills and Valleys in an Array | Easy | [View](./arrays-and-hashing/2210_count_hills_and_valleys_in_an_array.md) |
| 2553 | Separate the Digits in an Array | Easy | [View](./arrays-and-hashing/2553_separate_the_digits_in_an_array.md) |
| 2574 | Left and Right Sum Differences | Easy | [View](./arrays-and-hashing/2574_left_and_right_sum_differences.md) |
| 2615 | Sum of Distances | Medium | [View](./arrays-and-hashing/2615_sum_of_distances.md) |
| 2657 | Find the Prefix Common Array of Two Arrays | Medium | [View](./arrays-and-hashing/2657_find_the_prefix_common_array_of_two_arrays.md) |
| 2780 | Minimum Index of a Valid Split | Medium | [View](./arrays-and-hashing/2780_minimum_index_of_a_valid_split.md) |
| 2784 | Check if Array Is Good | Easy | [View](./arrays-and-hashing/2784_check_if_array_is_good.md) |
| 2845 | Count of Interesting Subarrays | Medium | [View](./arrays-and-hashing/2845_count_of_interesting_subarrays.md) |
| 2975 | Maximum Square Area by Removing Fences From a Field | Medium | [View](./arrays-and-hashing/2975_maximum_square_area_by_removing_fences_from_a_field.md) |
| 2996 | Smallest Missing Integer Greater Than Sequential Prefix Sum | Easy | [View](./arrays-and-hashing/2996_smallest_missing_integer_greater_than_sequential_prefix_sum.md) |
| 3005 | Count Elements With Maximum Frequency | Easy | [View](./arrays-and-hashing/3005_count_elements_with_maximum_frequency.md) |
| 3010 | Divide an Array Into Subarrays With Minimum Cost I | Easy | [View](./arrays-and-hashing/3010_divide_an_array_into_subarrays_with_minimum_cost_i.md) |
| 3020 | Find the Maximum Number of Elements in Subset | Medium | [View](./arrays-and-hashing/3020_find_the_maximum_number_of_elements_in_subset.md) |
| 3043 | Find the Length of the Longest Common Prefix | Medium | [View](./arrays-and-hashing/3043_find_the_length_of_the_longest_common_prefix.md) |
| 3069 | Distribute Elements Into Two Arrays I | Easy | [View](./arrays-and-hashing/3069_distribute_elements_into_two_arrays_i.md) |
| 3289 | The Two Sneaky Numbers of Digitville | Easy | [View](./arrays-and-hashing/3289_the_two_sneaky_numbers_of_digitville.md) |
| 3349 | Adjacent Increasing Subarrays Detection I | Easy | [View](./arrays-and-hashing/3349_adjacent_increasing_subarrays_detection_i.md) |
| 3354 | Make Array Elements Equal to Zero | Easy | [View](./arrays-and-hashing/3354_make_array_elements_equal_to_zero.md) |
| 3379 | Transformed Array | Easy | [View](./arrays-and-hashing/3379_transformed_array.md) |
| 3423 | Maximum Difference Between Adjacent Elements in a Circular Array | Easy | [View](./arrays-and-hashing/3423_maximum_difference_between_adjacent_elements_in_a_circular_array.md) |
| 3433 | Count Mentions Per User | Medium | [View](./arrays-and-hashing/3433_count_mentions_per_user.md) |
| 3471 | Find the Largest Almost Missing Integer | Easy | [View](./arrays-and-hashing/3471_find_the_largest_almost_missing_integer.md) |
| 3483 | Unique 3-Digit Even Numbers | Easy | [View](./arrays-and-hashing/3483_unique_3_digit_even_numbers.md) |
| 3512 | Minimum Operations to Make Array Sum Divisible by K | Medium | [View](./arrays-and-hashing/3512_minimum_operations_to_make_array_sum_divisible_by_k.md) |
| 3583 | Count Special Triplets | Medium | [View](./arrays-and-hashing/3583_count_special_triplets.md) |
| 3633 | Earliest Finish Time for Land and Water Rides I | Easy | [View](./arrays-and-hashing/3633_earliest_finish_time_for_land_and_water_rides_i.md) |
| 3635 | Earliest Finish Time for Land and Water Rides II | Medium | [View](./arrays-and-hashing/3635_earliest_finish_time_for_land_and_water_rides_ii.md) |
| 3651 | Transforming a Grid to Binary with Minimum Cost | Medium | [View](./arrays-and-hashing/3651_transforming_a_grid_to_binary_with_minimum_cost.md) |
| 3689 | Maximum Total Subarray Value I | Medium | [View](./arrays-and-hashing/3689_maximum_total_subarray_value_i.md) |
| 3718 | Smallest Missing Multiple of K | Easy | [View](./arrays-and-hashing/3718_smallest_missing_multiple_of_k.md) |
| 3719 | Count Connected Components in LCM Graph | Hard | [View](./arrays-and-hashing/3719_count_connected_components_in_lcm_graph.md) |
| 3731 | Find Missing Elements | Easy | [View](./arrays-and-hashing/3731_find_missing_elements.md) |
| 3737 | Count Subarrays With Majority Element I | Medium | [View](./arrays-and-hashing/3737_count_subarrays_with_majority_element_i.md) |
| 3740 | Find the Key of the Numbers | Medium | [View](./arrays-and-hashing/3740_find_the_key_of_the_numbers.md) |
| 3903 | Smallest Stable Index I | Easy | [View](./arrays-and-hashing/3903_smallest_stable_index_i.md) |
| 3904 | Smallest Stable Index II | Medium | [View](./arrays-and-hashing/3904_smallest_stable_index_ii.md) |

### Two Pointers

_19 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 11 | Container With Most Water | Medium | [View](./two-pointers/0011_container_with_most_water.md) |
| 75 | Sort Colors | Medium | [View](./two-pointers/0075_sort_colors.md) |
| 165 | Compare Version Numbers | Medium | [View](./two-pointers/0165_compare_version_numbers.md) |
| 611 | Valid Triangle Number | Medium | [View](./two-pointers/0611_valid_triangle_number.md) |
| 763 | Partition Labels | Medium | [View](./two-pointers/0763_partition_labels.md) |
| 838 | Push Dominoes | Medium | [View](./two-pointers/0838_push_dominoes.md) |
| 1498 | Number of Subsequences That Satisfy the Given Sum Condition | Medium | [View](./two-pointers/1498_number_of_subsequences_that_satisfy_the_given_sum_condition.md) |
| 1855 | Maximum Distance Between a Pair of Values | Medium | [View](./two-pointers/1855_maximum_distance_between_a_pair_of_values.md) |
| 1877 | Minimize Maximum Pair Sum in Array | Medium | [View](./two-pointers/1877_minimize_maximum_pair_sum_in_array.md) |
| 2040 | Kth Smallest Product of Two Sorted Arrays | Hard | [View](./two-pointers/2040_kth_smallest_product_of_two_sorted_arrays.md) |
| 2161 | Partition Array According to Given Pivot | Medium | [View](./two-pointers/2161_partition_array_according_to_given_pivot.md) |
| 2200 | Find All K-Distant Indices in an Array | Easy | [View](./two-pointers/2200_find_all_k_distant_indices_in_an_array.md) |
| 2300 | Successful Pairs of Spells and Potions | Medium | [View](./two-pointers/2300_successful_pairs_of_spells_and_potions.md) |
| 2410 | Maximum Matching of Players With Trainers | Medium | [View](./two-pointers/2410_maximum_matching_of_players_with_trainers.md) |
| 2563 | Count the Number of Fair Pairs | Medium | [View](./two-pointers/2563_count_the_number_of_fair_pairs.md) |
| 2570 | Merge Two 2D Arrays by Summing Values | Easy | [View](./two-pointers/2570_merge_two_2d_arrays_by_summing_values.md) |
| 3302 | Find the Lexicographically Smallest Valid Sequence | Medium | [View](./two-pointers/3302_find_the_lexicographically_smallest_valid_sequence.md) |
| 3403 | Find the Lexicographically Largest String From the Box I | Medium | [View](./two-pointers/3403_find_the_lexicographically_largest_string_from_the_box_i.md) |
| 3867 | Sum of GCD of Formed Pairs | Medium | [View](./two-pointers/3867_sum_of_gcd_of_formed_pairs.md) |

### Sliding Window

_31 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 837 | New 21 Game | Medium | [View](./sliding-window/0837_new_21_game.md) |
| 904 | Fruit Into Baskets | Medium | [View](./sliding-window/0904_fruit_into_baskets.md) |
| 1358 | Number of Substrings Containing All Three Characters | Medium | [View](./sliding-window/1358_number_of_substrings_containing_all_three_characters.md) |
| 1358 | Number of Substrings Containing All Three Characters (v2) | Medium | [View](./sliding-window/1358_number_of_substrings_containing_all_three_characters_v2.md) |
| 1493 | Longest Subarray of 1's After Deleting One Element | Medium | [View](./sliding-window/1493_longest_subarray_of_1s_after_deleting_one_element.md) |
| 1695 | Maximum Erasure Value | Medium | [View](./sliding-window/1695_maximum_erasure_value.md) |
| 1984 | Minimum Difference Between Highest and Lowest of K Scores | Easy | [View](./sliding-window/1984_minimum_difference_between_highest_and_lowest_of_k_scores.md) |
| 2106 | Maximum Fruits Harvested After at Most K Steps | Hard | [View](./sliding-window/2106_maximum_fruits_harvested_after_at_most_k_steps.md) |
| 2302 | Count Subarrays With Score Less Than K | Hard | [View](./sliding-window/2302_count_subarrays_with_score_less_than_k.md) |
| 2379 | Minimum Recolors to Get K Consecutive Black Blocks | Easy | [View](./sliding-window/2379_minimum_recolors_to_get_k_consecutive_black_blocks.md) |
| 2401 | Longest Nice Subarray | Medium | [View](./sliding-window/2401_longest_nice_subarray.md) |
| 2411 | Smallest Subarrays With Maximum Bitwise OR | Medium | [View](./sliding-window/2411_smallest_subarrays_with_maximum_bitwise_or.md) |
| 2528 | Maximize the Minimum Powered City | Hard | [View](./sliding-window/2528_maximize_the_minimum_powered_city.md) |
| 2537 | Count the Number of Good Subarrays | Medium | [View](./sliding-window/2537_count_the_number_of_good_subarrays.md) |
| 2799 | Count Complete Subarrays in an Array | Medium | [View](./sliding-window/2799_count_complete_subarrays_in_an_array.md) |
| 2904 | Shortest and Lexicographically Smallest Beautiful String | Medium | [View](./sliding-window/2904_shortest_and_lexicographically_smallest_beautiful_string.md) |
| 2958 | Length of Longest Subarray With at Most K Frequency | Medium | [View](./sliding-window/2958_length_of_longest_subarray_with_at_most_k_frequency.md) |
| 2962 | Count Subarrays Where Max Element Appears at Least K Times | Medium | [View](./sliding-window/2962_count_subarrays_where_max_element_appears_at_least_k_times.md) |
| 3090 | Maximum Length Substring With Two Occurrences | Easy | [View](./sliding-window/3090_maximum_length_substring_with_two_occurrences.md) |
| 3191 | Minimum Operations to Make Binary Array Elements Equal to One I | Medium | [View](./sliding-window/3191_minimum_operations_to_make_binary_array_elements_equal_to_one_i.md) |
| 3208 | Alternating Groups II | Medium | [View](./sliding-window/3208_alternating_groups_ii.md) |
| 3234 | Count the Number of Substrings With Dominant Ones | Medium | [View](./sliding-window/3234_count_the_number_of_substrings_with_dominant_ones.md) |
| 3306 | Count of Substrings Containing Every Vowel and K Consonants II | Medium | [View](./sliding-window/3306_count_of_substrings_containing_every_vowel_and_k_consonants_ii.md) |
| 3392 | Count Subarrays of Length Three With a Condition | Easy | [View](./sliding-window/3392_count_subarrays_of_length_three_with_a_condition.md) |
| 3439 | Reschedule Meetings for Maximum Free Time I | Medium | [View](./sliding-window/3439_reschedule_meetings_for_maximum_free_time_i.md) |
| 3443 | Maximum Difference Between Even and Odd Frequency II | Hard | [View](./sliding-window/3443_maximum_difference_between_even_and_odd_frequency_ii.md) |
| 3567 | Minimum Absolute Difference in Sliding Subarray | Easy | [View](./sliding-window/3567_minimum_absolute_difference_in_sliding_subarray.md) |
| 3634 | Count Partitions with Max-Min Difference at Most K | Medium | [View](./sliding-window/3634_count_partitions_with_max_min_difference_at_most_k.md) |
| 3666 | Minimum Element After Replacement with Digit Sum | Medium | [View](./sliding-window/3666_minimum_element_after_replacement_with_digit_sum.md) |
| 3713 | Maximum Sum of At Most K Even-Length Sublists | Medium | [View](./sliding-window/3713_maximum_sum_of_at_most_k_even_length_sublists.md) |
| 3714 | Find the Safest Path | Hard | [View](./sliding-window/3714_find_the_safest_path.md) |

### Stack & Queue

_13 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 85 | Maximal Rectangle | Hard | [View](./stack-and-queue/0085_maximal_rectangle.md) |
| 1081 | Smallest Subsequence of Distinct Characters | Medium | [View](./stack-and-queue/1081_smallest_subsequence_of_distinct_characters.md) |
| 1504 | Count Submatrices With All Ones | Medium | [View](./stack-and-queue/1504_count_submatrices_with_all_ones.md) |
| 1526 | Minimum Number of Increments on Subarrays to Form a Target Array | Hard | [View](./stack-and-queue/1526_minimum_number_of_increments_on_subarrays_to_form_a_target_array.md) |
| 1653 | Minimum Deletions to Make String Balanced | Medium | [View](./stack-and-queue/1653_minimum_deletions_to_make_string_balanced.md) |
| 1717 | Maximum Score From Removing Substrings | Medium | [View](./stack-and-queue/1717_maximum_score_from_removing_substrings.md) |
| 2197 | Replace Non-Coprime Numbers in Array | Hard | [View](./stack-and-queue/2197_replace_non_coprime_numbers_in_array.md) |
| 2434 | Using a Robot to Print the Lexicographically Smallest String | Medium | [View](./stack-and-queue/2434_using_a_robot_to_print_the_lexicographically_smallest_string.md) |
| 2444 | Count Subarrays With Fixed Bounds | Hard | [View](./stack-and-queue/2444_count_subarrays_with_fixed_bounds.md) |
| 2751 | Robot Collisions | Hard | [View](./stack-and-queue/2751_robot_collisions.md) |
| 2818 | Apply Operations to Maximize Score | Hard | [View](./stack-and-queue/2818_apply_operations_to_maximize_score.md) |
| 3170 | Lexicographically Minimum String After Removing Stars | Medium | [View](./stack-and-queue/3170_lexicographically_minimum_string_after_removing_stars.md) |
| 3542 | Minimum Operations to Convert All Elements to Zero | Medium | [View](./stack-and-queue/3542_minimum_operations_to_convert_all_elements_to_zero.md) |

### Binary Search

_24 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 153 | Find Minimum in Rotated Sorted Array | Medium | [View](./binary-search/0153_find_minimum_in_rotated_sorted_array.md) |
| 154 | Find Minimum in Rotated Sorted Array II | Hard | [View](./binary-search/0154_find_minimum_in_rotated_sorted_array_ii.md) |
| 278 | First Bad Version | Easy | [View](./binary-search/0278_first_bad_version.md) |
| 744 | Find Smallest Letter Greater Than Target | Easy | [View](./binary-search/0744_find_smallest_letter_greater_than_target.md) |
| 1351 | Count Negative Numbers in a Sorted Matrix | Easy | [View](./binary-search/1351_count_negative_numbers_in_a_sorted_matrix.md) |
| 1488 | Avoid Flood in the City | Medium | [View](./binary-search/1488_avoid_flood_in_the_city.md) |
| 1751 | Maximum Number of Events That Can Be Attended II | Hard | [View](./binary-search/1751_maximum_number_of_events_that_can_be_attended_ii.md) |
| 2071 | Maximum Number of Tasks You Can Assign | Hard | [View](./binary-search/2071_maximum_number_of_tasks_you_can_assign.md) |
| 2141 | Maximum Running Time of N Computers | Hard | [View](./binary-search/2141_maximum_running_time_of_n_computers.md) |
| 2154 | Keep Multiplying Found Values by Two | Easy | [View](./binary-search/2154_keep_multiplying_found_values_by_two.md) |
| 2226 | Maximum Candies Allocated to K Children | Medium | [View](./binary-search/2226_maximum_candies_allocated_to_k_children.md) |
| 2529 | Maximum Count of Positive Integer and Negative Integer | Easy | [View](./binary-search/2529_maximum_count_of_positive_integer_and_negative_integer.md) |
| 2560 | House Robber IV | Medium | [View](./binary-search/2560_house_robber_iv.md) |
| 2594 | Minimum Time to Repair Cars | Medium | [View](./binary-search/2594_minimum_time_to_repair_cars.md) |
| 2616 | Minimize the Maximum Difference of Pairs | Medium | [View](./binary-search/2616_minimize_the_maximum_difference_of_pairs.md) |
| 3116 | Kth Smallest Amount With Single Denomination Combination | Hard | [View](./binary-search/3116_kth_smallest_amount_with_single_denomination_combination.md) |
| 3161 | Block Placement Queries | Hard | [View](./binary-search/3161_block_placement_queries.md) |
| 3296 | Minimum Number of Seconds to Make Mountain Height Zero | Medium | [View](./binary-search/3296_minimum_number_of_seconds_to_make_mountain_height_zero.md) |
| 3312 | Sorted GCD Pair Queries | Hard | [View](./binary-search/3312_sorted_gcd_pair_queries.md) |
| 3350 | Adjacent Increasing Subarrays Detection II | Medium | [View](./binary-search/3350_adjacent_increasing_subarrays_detection_ii.md) |
| 3356 | Zero Array Transformation II | Medium | [View](./binary-search/3356_zero_array_transformation_ii.md) |
| 3464 | Maximize the Distance Between Points on a Square | Hard | [View](./binary-search/3464_maximize_the_distance_between_points_on_a_square.md) |
| 3488 | Closest Equal Element Queries | Medium | [View](./binary-search/3488_closest_equal_element_queries.md) |
| 3655 | Count Servers That Have Met Threshold | Hard | [View](./binary-search/3655_count_servers_that_have_met_threshold.md) |

### Linked List

_7 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 61 | Rotate List | Medium | [View](./linked-list/0061_rotate_list.md) |
| 1290 | Convert Binary Number in a Linked List to Integer | Easy | [View](./linked-list/1290_convert_binary_number_in_a_linked_list_to_integer.md) |
| 2058 | Find the Minimum and Maximum Number of Nodes Between Critical Points | Medium | [View](./linked-list/2058_find_the_minimum_and_maximum_number_of_nodes_between_critical_points.md) |
| 2095 | Delete the Middle Node of a Linked List | Medium | [View](./linked-list/2095_delete_the_middle_node_of_a_linked_list.md) |
| 2130 | Maximum Twin Sum of a Linked List | Medium | [View](./linked-list/2130_maximum_twin_sum_of_a_linked_list.md) |
| 3217 | Delete Nodes From Linked List Present in Array | Medium | [View](./linked-list/3217_delete_nodes_from_linked_list_present_in_array.md) |
| 3510 | Minimum Pair Removal to Sort Array II | Hard | [View](./linked-list/3510_minimum_pair_removal_to_sort_array_ii.md) |

### Trees

_18 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 110 | Balanced Binary Tree | Easy | [View](./trees/0110_balanced_binary_tree.md) |
| 1123 | Lowest Common Ancestor of Deepest Leaves | Medium | [View](./trees/1123_lowest_common_ancestor_of_deepest_leaves.md) |
| 1161 | Maximum Level Sum of a Binary Tree | Medium | [View](./trees/1161_maximum_level_sum_of_a_binary_tree.md) |
| 1382 | Balance a Binary Search Tree | Medium | [View](./trees/1382_balance_a_binary_search_tree.md) |
| 2179 | Count Good Triplets in an Array | Hard | [View](./trees/2179_count_good_triplets_in_an_array.md) |
| 2196 | Create Binary Tree From Descriptions | Medium | [View](./trees/2196_create_binary_tree_from_descriptions.md) |
| 2265 | Count Nodes Equal to Average of Subtree | Medium | [View](./trees/2265_count_nodes_equal_to_average_of_subtree.md) |
| 2322 | Minimum Score After Removals on a Tree | Hard | [View](./trees/2322_minimum_score_after_removals_on_a_tree.md) |
| 2872 | Maximum Number of K-Divisible Components | Hard | [View](./trees/2872_maximum_number_of_k_divisible_components.md) |
| 3068 | Find the Maximum Sum of Node Values | Hard | [View](./trees/3068_find_the_maximum_sum_of_node_values.md) |
| 3372 | Maximize the Number of Target Nodes After Connecting Trees I | Medium | [View](./trees/3372_maximize_the_number_of_target_nodes_after_connecting_trees_i.md) |
| 3373 | Maximize the Number of Target Nodes After Connecting Trees II | Hard | [View](./trees/3373_maximize_the_number_of_target_nodes_after_connecting_trees_ii.md) |
| 3477 | Fruits Into Baskets II | Medium | [View](./trees/3477_fruits_into_baskets_ii.md) |
| 3479 | Fruits Into Baskets III | Medium | [View](./trees/3479_fruits_into_baskets_iii.md) |
| 3558 | Number of Ways to Assign Edge Weights I | Medium | [View](./trees/3558_number_of_ways_to_assign_edge_weights_i.md) |
| 3559 | Number of Ways to Assign Edge Weights II | Hard | [View](./trees/3559_number_of_ways_to_assign_edge_weights_ii.md) |
| 3562 | Maximum Profit from Trading Stocks with Discounts | Hard | [View](./trees/3562_maximum_profit_from_trading_stocks_with_discounts.md) |
| 3721 | Count Non-Decreasing Subarrays After K Operations | Hard | [View](./trees/3721_count_non_decreasing_subarrays_after_k_operations.md) |

### Trie

_4 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 386 | Lexicographical Numbers | Medium | [View](./trie/0386_lexicographical_numbers.md) |
| 440 | K-th Smallest in Lexicographical Order | Hard | [View](./trie/0440_kth_smallest_in_lexicographical_order.md) |
| 1233 | Remove Sub-Folders from the Filesystem | Medium | [View](./trie/1233_remove_sub_folders_from_the_filesystem.md) |
| 3093 | Longest Common Suffix Queries | Hard | [View](./trie/3093_longest_common_suffix_queries.md) |

### Heap / Priority Queue

_13 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 407 | Trapping Rain Water II | Hard | [View](./heap/0407_trapping_rain_water_ii.md) |
| 1353 | Maximum Number of Events That Can Be Attended | Medium | [View](./heap/1353_maximum_number_of_events_that_can_be_attended.md) |
| 1792 | Maximum Average Pass Ratio | Medium | [View](./heap/1792_maximum_average_pass_ratio.md) |
| 2099 | Find Subsequence of Length K With the Largest Sum | Easy | [View](./heap/2099_find_subsequence_of_length_k_with_the_largest_sum.md) |
| 2163 | Minimum Difference in Sums After Removal of Elements | Hard | [View](./heap/2163_minimum_difference_in_sums_after_removal_of_elements.md) |
| 2402 | Meeting Rooms III | Hard | [View](./heap/2402_meeting_rooms_iii.md) |
| 2402 | Meeting Rooms III | Hard | [View](./heap/2402_meeting_rooms_iii_v2.md) |
| 2812 | Find the Safest Path in a Grid | Medium | [View](./heap/2812_find_the_safest_path_in_a_grid.md) |
| 3013 | Divide an Array Into Subarrays With Minimum Cost II | Hard | [View](./heap/3013_divide_an_array_into_subarrays_with_minimum_cost_ii.md) |
| 3318 | Find X-Sum of All K-Long Subarrays I | Easy | [View](./heap/3318_find_x_sum_of_all_k_long_subarrays_i.md) |
| 3321 | Find X-Sum of All K-Long Subarrays II | Hard | [View](./heap/3321_find_x_sum_of_all_k_long_subarrays_ii.md) |
| 3362 | Zero Array Transformation III | Medium | [View](./heap/3362_zero_array_transformation_iii.md) |
| 3691 | Maximum Total Subarray Value II | Hard | [View](./heap/3691_maximum_total_subarray_value_ii.md) |

### Intervals

_5 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 57 | Insert Interval | Medium | [View](./intervals/0057_insert_interval.md) |
| 1288 | Remove Covered Intervals | Medium | [View](./intervals/1288_remove_covered_intervals.md) |
| 3169 | Count Days Without Meetings | Medium | [View](./intervals/3169_count_days_without_meetings.md) |
| 3347 | Maximum Frequency of an Element After Performing Operations II | Hard | [View](./intervals/3347_maximum_frequency_of_an_element_after_performing_operations_ii.md) |
| 3355 | Zero Array Transformation I | Medium | [View](./intervals/3355_zero_array_transformation_i.md) |

### Greedy

_57 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 135 | Candy | Hard | [View](./greedy/0135_candy.md) |
| 717 | 1-bit and 2-bit Characters | Easy | [View](./greedy/0717_1_bit_and_2_bit_characters.md) |
| 757 | Set Intersection Size At Least Two | Hard | [View](./greedy/0757_set_intersection_size_at_least_two.md) |
| 781 | Rabbits in Forest | Medium | [View](./greedy/0781_rabbits_in_forest.md) |
| 955 | Delete Columns to Make Sorted II | Medium | [View](./greedy/0955_delete_columns_to_make_sorted_ii.md) |
| 976 | Largest Perimeter Triangle | Easy | [View](./greedy/0976_largest_perimeter_triangle.md) |
| 1007 | Minimum Domino Rotations For Equal Row | Medium | [View](./greedy/1007_minimum_domino_rotations_for_equal_row.md) |
| 1323 | Maximum 69 Number | Easy | [View](./greedy/1323_maximum_69_number.md) |
| 1386 | Cinema Seat Allocation | Medium | [View](./greedy/1386_cinema_seat_allocation.md) |
| 1432 | Max Difference You Can Get from Changing an Integer | Medium | [View](./greedy/1432_max_difference_you_can_get_from_changing_an_integer.md) |
| 1536 | Minimum Swaps to Arrange a Binary Grid | Medium | [View](./greedy/1536_minimum_swaps_to_arrange_a_binary_grid.md) |
| 1665 | Minimum Initial Energy to Finish Tasks | Hard | [View](./greedy/1665_minimum_initial_energy_to_finish_tasks.md) |
| 1689 | Partitioning Into Minimum Number of Deci-Binary Numbers | Medium | [View](./greedy/1689_partitioning_into_minimum_number_of_deci_binary_numbers.md) |
| 1733 | Minimum Number of People to Teach | Medium | [View](./greedy/1733_minimum_number_of_people_to_teach.md) |
| 1833 | Maximum Ice Cream Bars | Medium | [View](./greedy/1833_maximum_ice_cream_bars.md) |
| 1846 | Maximum Element After Decreasing and Rearranging | Medium | [View](./greedy/1846_maximum_element_after_decreasing_and_rearranging.md) |
| 2016 | Maximum Difference Between Increasing Elements | Easy | [View](./greedy/2016_maximum_difference_between_increasing_elements.md) |
| 2078 | Two Furthest Houses With Different Colors | Easy | [View](./greedy/2078_two_furthest_houses_with_different_colors.md) |
| 2091 | Removing Minimum and Maximum From Array | Medium | [View](./greedy/2091_removing_minimum_and_maximum_from_array.md) |
| 2126 | Destroying Asteroids | Medium | [View](./greedy/2126_destroying_asteroids.md) |
| 2131 | Longest Palindrome by Concatenating Two Letter Words | Medium | [View](./greedy/2131_longest_palindrome_by_concatenating_two_letter_words.md) |
| 2294 | Partition Array Such That Maximum Difference Is K | Medium | [View](./greedy/2294_partition_array_such_that_maximum_difference_is_k.md) |
| 2483 | Minimum Penalty for a Shop | Medium | [View](./greedy/2483_minimum_penalty_for_a_shop.md) |
| 2551 | Put Marbles in Bags | Hard | [View](./greedy/2551_put_marbles_in_bags.md) |
| 2561 | Rearranging Fruits | Hard | [View](./greedy/2561_rearranging_fruits.md) |
| 2566 | Maximum Difference by Remapping a Digit | Easy | [View](./greedy/2566_maximum_difference_by_remapping_a_digit.md) |
| 2598 | Smallest Missing Non-negative Integer After Operations | Medium | [View](./greedy/2598_smallest_missing_non_negative_integer_after_operations.md) |
| 2829 | Determine the Minimum Sum of a k-Avoiding Array | Medium | [View](./greedy/2829_determine_the_minimum_sum_of_a_k_avoiding_array.md) |
| 2873 | Maximum Value of an Ordered Triplet I | Easy | [View](./greedy/2873_maximum_value_of_an_ordered_triplet_i.md) |
| 2874 | Maximum Value of an Ordered Triplet II | Medium | [View](./greedy/2874_maximum_value_of_an_ordered_triplet_ii.md) |
| 2900 | Longest Unequal Adjacent Groups Subsequence I | Easy | [View](./greedy/2900_longest_unequal_adjacent_groups_subsequence_i.md) |
| 2918 | Minimum Equal Sum of Two Arrays After Replacing Zeros | Medium | [View](./greedy/2918_minimum_equal_sum_of_two_arrays_after_replacing_zeros.md) |
| 2943 | Maximize Area of Square Hole in Grid | Medium | [View](./greedy/2943_maximize_area_of_square_hole_in_grid.md) |
| 2966 | Divide Array Into Arrays With Max Difference | Medium | [View](./greedy/2966_divide_array_into_arrays_with_max_difference.md) |
| 3014 | Minimum Number of Pushes to Type Word I | Easy | [View](./greedy/3014_minimum_number_of_pushes_to_type_word_i.md) |
| 3016 | Minimum Number of Pushes to Type Word II | Medium | [View](./greedy/3016_minimum_number_of_pushes_to_type_word_ii.md) |
| 3074 | Apple Redistribution into Boxes | Easy | [View](./greedy/3074_apple_redistribution_into_boxes.md) |
| 3075 | Maximize Happiness of Selected Children | Medium | [View](./greedy/3075_maximize_happiness_of_selected_children.md) |
| 3085 | Minimum Deletions to Make String K-Special | Medium | [View](./greedy/3085_minimum_deletions_to_make_string_k_special.md) |
| 3228 | Maximum Number of Operations to Move Ones to the End | Medium | [View](./greedy/3228_maximum_number_of_operations_to_move_ones_to_the_end.md) |
| 3348 | Smallest Divisible Digit Product II | Hard | [View](./greedy/3348_smallest_divisible_digit_product_ii.md) |
| 3375 | Minimum Operations to Make Array Values Equal to K | Easy | [View](./greedy/3375_minimum_operations_to_make_array_values_equal_to_k.md) |
| 3394 | Check if Grid can be Cut into Sections | Medium | [View](./greedy/3394_check_if_grid_can_be_cut_into_sections.md) |
| 3396 | Minimum Number of Operations to Make Elements in Array Distinct | Easy | [View](./greedy/3396_minimum_number_of_operations_to_make_elements_in_array_distinct.md) |
| 3397 | Maximum Number of Distinct Elements After Operations | Medium | [View](./greedy/3397_maximum_number_of_distinct_elements_after_operations.md) |
| 3440 | Reschedule Meetings for Maximum Free Time II | Medium | [View](./greedy/3440_reschedule_meetings_for_maximum_free_time_ii.md) |
| 3445 | Maximum Manhattan Distance After K Changes | Medium | [View](./greedy/3445_maximum_manhattan_distance_after_k_changes.md) |
| 3474 | Lexicographically Smallest Generated String | Hard | [View](./greedy/3474_lexicographically_smallest_generated_string.md) |
| 3480 | Maximize Subarrays After Removing One Conflicting Pair | Hard | [View](./greedy/3480_maximize_subarrays_after_removing_one_conflicting_pair.md) |
| 3487 | Maximum Unique Subarray Sum | Easy | [View](./greedy/3487_maximum_unique_subarray_sum.md) |
| 3494 | Find the Minimum Amount of Time to Brew All Potions | Medium | [View](./greedy/3494_find_the_minimum_amount_of_time_to_brew_all_potions.md) |
| 3507 | Minimum Pair Removal to Sort Array I | Easy | [View](./greedy/3507_minimum_pair_removal_to_sort_array_i.md) |
| 3548 | Equal Sum Grid Partition II | Hard | [View](./greedy/3548_equal_sum_grid_partition_ii.md) |
| 3637 | Count Number of Balanced Permutations | Hard | [View](./greedy/3637_count_number_of_balanced_permutations.md) |
| 3660 | Jump Game IX | Medium | [View](./greedy/3660_jump_game_ix.md) |
| 3720 | Lexicographically Smallest Permutation Greater Than Target | Medium | [View](./greedy/3720_lexicographically_smallest_permutation_greater_than_target.md) |
| 3734 | Lexicographically Smallest Palindromic Permutation Greater Than Target | Hard | [View](./greedy/3734_lexicographically_smallest_palindromic_permutation_greater_than_target.md) |

### Backtracking

_6 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 37 | Sudoku Solver | Hard | [View](./backtracking/0037_sudoku_solver.md) |
| 679 | 24 Game | Hard | [View](./backtracking/0679_24_game.md) |
| 1863 | Sum of All Subset XOR Totals | Easy | [View](./backtracking/1863_sum_of_all_subset_xor_totals.md) |
| 1980 | Find Unique Binary String | Medium | [View](./backtracking/1980_find_unique_binary_string.md) |
| 2014 | Longest Subsequence Repeated k Times | Hard | [View](./backtracking/2014_longest_subsequence_repeated_k_times.md) |
| 2044 | Count Number of Maximum Bitwise-OR Subsets | Medium | [View](./backtracking/2044_count_number_of_maximum_bitwise_or_subsets.md) |

### Graphs

_23 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 1298 | Maximum Candies You Can Get From Boxes | Hard | [View](./graphs/1298_maximum_candies_you_can_get_from_boxes.md) |
| 1306 | Jump Game III | Medium | [View](./graphs/1306_jump_game_iii.md) |
| 1345 | Jump Game IV | Hard | [View](./graphs/1345_jump_game_iv.md) |
| 1791 | Find Center of Star Graph | Easy | [View](./graphs/1791_find_center_of_star_graph.md) |
| 1857 | Largest Color Value in a Directed Graph | Hard | [View](./graphs/1857_largest_color_value_in_a_directed_graph.md) |
| 1976 | Number of Ways to Arrive at Destination | Medium | [View](./graphs/1976_number_of_ways_to_arrive_at_destination.md) |
| 1976 | Number of Ways to Arrive at Destination | Medium | [View](./graphs/1976_number_of_ways_to_arrive_at_destination_v2.md) |
| 2115 | Find All Possible Recipes from Given Supplies | Medium | [View](./graphs/2115_find_all_possible_recipes_from_given_supplies.md) |
| 2359 | Find Closest Node to Given Two Nodes | Medium | [View](./graphs/2359_find_closest_node_to_given_two_nodes.md) |
| 2492 | Minimum Score of a Path Between Two Cities | Medium | [View](./graphs/2492_minimum_score_of_a_path_between_two_cities.md) |
| 2976 | Minimum Cost to Convert String I | Medium | [View](./graphs/2976_minimum_cost_to_convert_string_i.md) |
| 2977 | Minimum Cost to Convert String II | Hard | [View](./graphs/2977_minimum_cost_to_convert_string_ii.md) |
| 3286 | Find a Safe Walk Through a Grid | Medium | [View](./graphs/3286_find_a_safe_walk_through_a_grid.md) |
| 3310 | Remove Methods From Project | Medium | [View](./graphs/3310_remove_methods_from_project.md) |
| 3341 | Find Minimum Time to Reach Last Room I | Medium | [View](./graphs/3341_find_minimum_time_to_reach_last_room_i.md) |
| 3342 | Find Minimum Time to Reach Last Room II | Medium | [View](./graphs/3342_find_minimum_time_to_reach_last_room_ii.md) |
| 3532 | Path Existence Queries in a Graph I | Medium | [View](./graphs/3532_path_existence_queries_in_a_graph_i.md) |
| 3534 | Path Existence Queries in a Graph II | Hard | [View](./graphs/3534_path_existence_queries_in_a_graph_ii.md) |
| 3568 | Minimum Moves to Clean the Classroom | Medium | [View](./graphs/3568_minimum_moves_to_clean_the_classroom.md) |
| 3620 | Network Recovery Pathways | Hard | [View](./graphs/3620_network_recovery_pathways.md) |
| 3629 | Minimum Jumps to Reach End via Prime Teleportation | Medium | [View](./graphs/3629_minimum_jumps_to_reach_end_via_prime_teleportation.md) |
| 3640 | Maximum Manhattan Distance After K Changes | Medium | [View](./graphs/3640_maximum_manhattan_distance_after_k_changes.md) |
| 3661 | Select K Disjoint Special Substrings | Hard | [View](./graphs/3661_select_k_disjoint_special_substrings.md) |

### Union Find

_11 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 778 | Swim in Rising Water | Hard | [View](./union-find/0778_swim_in_rising_water.md) |
| 1061 | Lexicographically Smallest Equivalent String | Medium | [View](./union-find/1061_lexicographically_smallest_equivalent_string.md) |
| 1559 | Detect Cycles in 2D Grid | Medium | [View](./union-find/1559_detect_cycles_in_2d_grid.md) |
| 1722 | Minimize Hamming Distance After Swap Operations | Medium | [View](./union-find/1722_minimize_hamming_distance_after_swap_operations.md) |
| 2092 | Find All People With Secret | Hard | [View](./union-find/2092_find_all_people_with_secret.md) |
| 2503 | Maximum Number of Points From Grid Queries | Hard | [View](./union-find/2503_maximum_number_of_points_from_grid_queries.md) |
| 2685 | Count the Number of Complete Components | Medium | [View](./union-find/2685_count_the_number_of_complete_components.md) |
| 2685 | Count the Number of Complete Components (v2) | Medium | [View](./union-find/2685_count_the_number_of_complete_components_v2.md) |
| 2948 | Make Lexicographically Smallest Array by Swapping Elements | Medium | [View](./union-find/2948_make_lexicographically_smallest_array_by_swapping_elements.md) |
| 3108 | Minimum Cost Walk in Weighted Graph | Hard | [View](./union-find/3108_minimum_cost_walk_in_weighted_graph.md) |
| 3607 | Power Grid Maintenance | Medium | [View](./union-find/3607_power_grid_maintenance.md) |

### Dynamic Programming

_66 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 115 | Distinct Subsequences | Hard | [View](./dynamic-programming/0115_distinct_subsequences.md) |
| 118 | Pascal's Triangle | Easy | [View](./dynamic-programming/0118_pascals_triangle.md) |
| 120 | Triangle | Medium | [View](./dynamic-programming/0120_triangle.md) |
| 368 | Largest Divisible Subset | Medium | [View](./dynamic-programming/0368_largest_divisible_subset.md) |
| 396 | Rotate Function | Medium | [View](./dynamic-programming/0396_rotate_function.md) |
| 416 | Partition Equal Subset Sum | Medium | [View](./dynamic-programming/0416_partition_equal_subset_sum.md) |
| 474 | Ones and Zeroes | Medium | [View](./dynamic-programming/0474_ones_and_zeroes.md) |
| 486 | Predict the Winner | Medium | [View](./dynamic-programming/0486_predict_the_winner.md) |
| 712 | Minimum ASCII Delete Sum for Two Strings | Medium | [View](./dynamic-programming/0712_minimum_ascii_delete_sum_for_two_strings.md) |
| 790 | Domino and Tromino Tiling | Medium | [View](./dynamic-programming/0790_domino_and_tromino_tiling.md) |
| 799 | Champagne Tower | Medium | [View](./dynamic-programming/0799_champagne_tower.md) |
| 808 | Soup Servings | Medium | [View](./dynamic-programming/0808_soup_servings.md) |
| 877 | Stone Game | Medium | [View](./dynamic-programming/0877_stone_game.md) |
| 898 | Bitwise ORs of Subarrays | Medium | [View](./dynamic-programming/0898_bitwise_ors_of_subarrays.md) |
| 940 | Distinct Subsequences II | Hard | [View](./dynamic-programming/0940_distinct_subsequences_ii.md) |
| 960 | Delete Columns to Make Sorted III | Hard | [View](./dynamic-programming/0960_delete_columns_to_make_sorted_iii.md) |
| 1039 | Minimum Score Triangulation of Polygon | Medium | [View](./dynamic-programming/1039_minimum_score_triangulation_of_polygon.md) |
| 1140 | Stone Game II | Medium | [View](./dynamic-programming/1140_stone_game_ii.md) |
| 1262 | Greatest Sum Divisible by Three | Medium | [View](./dynamic-programming/1262_greatest_sum_divisible_by_three.md) |
| 1277 | Count Square Submatrices with All Ones | Medium | [View](./dynamic-programming/1277_count_square_submatrices_with_all_ones.md) |
| 1301 | Number of Paths with Max Score | Hard | [View](./dynamic-programming/1301_number_of_paths_with_max_score.md) |
| 1406 | Stone Game III | Hard | [View](./dynamic-programming/1406_stone_game_iii.md) |
| 1411 | Number of Ways to Paint N × 3 Grid | Hard | [View](./dynamic-programming/1411_number_of_ways_to_paint_n_x_3_grid.md) |
| 1458 | Max Dot Product of Two Subsequences | Hard | [View](./dynamic-programming/1458_max_dot_product_of_two_subsequences.md) |
| 1510 | Stone Game IV | Hard | [View](./dynamic-programming/1510_stone_game_iv.md) |
| 1563 | Stone Game V | Hard | [View](./dynamic-programming/1563_stone_game_v.md) |
| 1578 | Minimum Time to Make Rope Colorful | Medium | [View](./dynamic-programming/1578_minimum_time_to_make_rope_colorful.md) |
| 1594 | Maximum Non Negative Product in a Matrix | Medium | [View](./dynamic-programming/1594_maximum_non_negative_product_in_a_matrix.md) |
| 1611 | Minimum One Bit Operations to Make Integers Zero | Hard | [View](./dynamic-programming/1611_minimum_one_bit_operations_to_make_integers_zero.md) |
| 1871 | Jump Game VII | Medium | [View](./dynamic-programming/1871_jump_game_vii.md) |
| 1872 | Stone Game VIII | Hard | [View](./dynamic-programming/1872_stone_game_viii.md) |
| 1900 | The Earliest and Latest Rounds Where Players Compete | Hard | [View](./dynamic-programming/1900_the_earliest_and_latest_rounds_where_players_compete.md) |
| 1931 | Painting a Grid With Three Different Colors | Hard | [View](./dynamic-programming/1931_painting_a_grid_with_three_different_colors.md) |
| 2054 | Two Best Non-Overlapping Events | Medium | [View](./dynamic-programming/2054_two_best_non_overlapping_events.md) |
| 2110 | Number of Smooth Descent Periods of a Stock | Medium | [View](./dynamic-programming/2110_number_of_smooth_descent_periods_of_a_stock.md) |
| 2140 | Solving Questions With Brainpower | Medium | [View](./dynamic-programming/2140_solving_questions_with_brainpower.md) |
| 2147 | Number of Ways to Divide a Long Corridor | Hard | [View](./dynamic-programming/2147_number_of_ways_to_divide_a_long_corridor.md) |
| 2311 | Longest Binary Subsequence Less Than or Equal to K | Medium | [View](./dynamic-programming/2311_longest_binary_subsequence_less_than_or_equal_to_k.md) |
| 2327 | Number of People Aware of a Secret | Medium | [View](./dynamic-programming/2327_number_of_people_aware_of_a_secret.md) |
| 2338 | Count the Number of Ideal Arrays | Hard | [View](./dynamic-programming/2338_count_the_number_of_ideal_arrays.md) |
| 2435 | Paths in Matrix Whose Sum Is Divisible by K | Hard | [View](./dynamic-programming/2435_paths_in_matrix_whose_sum_is_divisible_by_k.md) |
| 2472 | Maximum Number of Non-overlapping Palindrome Substrings | Hard | [View](./dynamic-programming/2472_maximum_number_of_non_overlapping_palindrome_substrings.md) |
| 2573 | Find the String with LCP | Hard | [View](./dynamic-programming/2573_find_the_string_with_lcp.md) |
| 2770 | Maximum Number of Jumps to Reach the Last Index | Medium | [View](./dynamic-programming/2770_maximum_number_of_jumps_to_reach_the_last_index.md) |
| 2787 | Ways to Express an Integer as Sum of Powers | Medium | [View](./dynamic-programming/2787_ways_to_express_an_integer_as_sum_of_powers.md) |
| 2901 | Longest Unequal Adjacent Groups Subsequence II | Medium | [View](./dynamic-programming/2901_longest_unequal_adjacent_groups_subsequence_ii.md) |
| 2999 | Count the Number of Powerful Integers | Hard | [View](./dynamic-programming/2999_count_the_number_of_powerful_integers.md) |
| 3003 | Maximize the Number of Partitions After Operations | Hard | [View](./dynamic-programming/3003_maximize_the_number_of_partitions_after_operations.md) |
| 3129 | Find All Possible Stable Binary Arrays I | Medium | [View](./dynamic-programming/3129_find_all_possible_stable_binary_arrays_i.md) |
| 3130 | Find All Possible Stable Binary Arrays II | Hard | [View](./dynamic-programming/3130_find_all_possible_stable_binary_arrays_ii.md) |
| 3147 | Taking Maximum Energy From the Mystic Dungeon | Medium | [View](./dynamic-programming/3147_taking_maximum_energy_from_the_mystic_dungeon.md) |
| 3186 | Maximum Total Damage With Spell Casting | Medium | [View](./dynamic-programming/3186_maximum_total_damage_with_spell_casting.md) |
| 3202 | Find the Maximum Length of Valid Subsequence II | Medium | [View](./dynamic-programming/3202_find_the_maximum_length_of_valid_subsequence_ii.md) |
| 3225 | Maximum Score From Grid Operations | Hard | [View](./dynamic-programming/3225_maximum_score_from_grid_operations.md) |
| 3335 | Total Characters in String After Transformations I | Medium | [View](./dynamic-programming/3335_total_characters_in_string_after_transformations_i.md) |
| 3336 | Find the Number of Subsequences With Equal GCD | Hard | [View](./dynamic-programming/3336_find_the_number_of_subsequences_with_equal_gcd.md) |
| 3343 | Count Number of Balanced Permutations | Hard | [View](./dynamic-programming/3343_count_number_of_balanced_permutations.md) |
| 3363 | Find the Maximum Number of Fruits Collected | Hard | [View](./dynamic-programming/3363_find_the_maximum_number_of_fruits_collected.md) |
| 3381 | Maximum Subarray Sum With Length Divisible by K | Medium | [View](./dynamic-programming/3381_maximum_subarray_sum_with_length_divisible_by_k.md) |
| 3414 | Maximum Score of Non-overlapping Intervals | Hard | [View](./dynamic-programming/3414_maximum_score_of_non_overlapping_intervals.md) |
| 3459 | Length of Longest V-Shaped Diagonal Segment | Hard | [View](./dynamic-programming/3459_length_of_longest_v_shaped_diagonal_segment.md) |
| 3530 | Maximum Profit from Valid Topological Order in DAG | Hard | [View](./dynamic-programming/3530_maximum_profit_from_valid_topological_order_in_dag.md) |
| 3539 | Find Sum of Array Product of Magical Sequences | Hard | [View](./dynamic-programming/3539_find_sum_of_array_product_of_magical_sequences.md) |
| 3650 | Longest Subsequence with Decreasing Adjacent Difference | Hard | [View](./dynamic-programming/3650_longest_subsequence_with_decreasing_adjacent_difference.md) |
| 3699 | Number of ZigZag Arrays I | Hard | [View](./dynamic-programming/3699_number_of_zigzag_arrays_i.md) |
| 3700 | Number of ZigZag Arrays II | Hard | [View](./dynamic-programming/3700_number_of_zigzag_arrays_ii.md) |

### Bit Manipulation

_22 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 190 | Reverse Bits | Easy | [View](./bit-manipulation/0190_reverse_bits.md) |
| 231 | Power of Two | Easy | [View](./bit-manipulation/0231_power_of_two.md) |
| 342 | Power of Four | Easy | [View](./bit-manipulation/0342_power_of_four.md) |
| 693 | Binary Number with Alternating Bits | Easy | [View](./bit-manipulation/0693_binary_number_with_alternating_bits.md) |
| 762 | Prime Number of Set Bits in Binary Representation | Easy | [View](./bit-manipulation/0762_prime_number_of_set_bits_in_binary_representation.md) |
| 868 | Binary Gap | Easy | [View](./bit-manipulation/0868_binary_gap.md) |
| 1009 | Complement of Base 10 Integer | Easy | [View](./bit-manipulation/1009_complement_of_base_10_integer.md) |
| 1356 | Sort Integers by The Number of 1 Bits | Easy | [View](./bit-manipulation/1356_sort_integers_by_the_number_of_1_bits.md) |
| 1404 | Number of Steps to Reduce a Number in Binary Representation to One | Medium | [View](./bit-manipulation/1404_number_of_steps_to_reduce_a_number_in_binary_representation_to_one.md) |
| 1461 | Check If a String Contains All Binary Codes of Size K | Medium | [View](./bit-manipulation/1461_check_if_a_string_contains_all_binary_codes_of_size_k.md) |
| 1680 | Concatenation of Consecutive Binary Numbers | Medium | [View](./bit-manipulation/1680_concatenation_of_consecutive_binary_numbers.md) |
| 2419 | Longest Subarray With Maximum Bitwise AND | Medium | [View](./bit-manipulation/2419_longest_subarray_with_maximum_bitwise_and.md) |
| 2438 | Range Product Queries of Powers | Medium | [View](./bit-manipulation/2438_range_product_queries_of_powers.md) |
| 2749 | Minimum Operations to Make the Integer Zero | Medium | [View](./bit-manipulation/2749_minimum_operations_to_make_the_integer_zero.md) |
| 3304 | Find the K-th Character in String Game I | Easy | [View](./bit-manipulation/3304_find_the_k_th_character_in_string_game_i.md) |
| 3307 | Find the K-th Character in String Game II | Hard | [View](./bit-manipulation/3307_find_the_k_th_character_in_string_game_ii.md) |
| 3314 | Construct the Minimum Bitwise Array I | Easy | [View](./bit-manipulation/3314_construct_the_minimum_bitwise_array_i.md) |
| 3315 | Construct the Minimum Bitwise Array II | Medium | [View](./bit-manipulation/3315_construct_the_minimum_bitwise_array_ii.md) |
| 3370 | Smallest Number With All Set Bits | Easy | [View](./bit-manipulation/3370_smallest_number_with_all_set_bits.md) |
| 3513 | Number of Unique XOR Triplets I | Medium | [View](./bit-manipulation/3513_number_of_unique_xor_triplets_i.md) |
| 3514 | Number of Unique XOR Triplets II | Medium | [View](./bit-manipulation/3514_number_of_unique_xor_triplets_ii.md) |
| 3702 | Longest Subsequence With Non-Zero Bitwise XOR | Medium | [View](./bit-manipulation/3702_longest_subsequence_with_non_zero_bitwise_xor.md) |

### Math & Geometry

_62 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 66 | Plus One | Easy | [View](./math-and-geometry/0066_plus_one.md) |
| 66 | Plus One (v2) | Easy | [View](./math-and-geometry/0066_plus_one_v2.md) |
| 326 | Power of Three | Easy | [View](./math-and-geometry/0326_power_of_three.md) |
| 628 | Maximum Product of Three Numbers | Easy | [View](./math-and-geometry/0628_maximum_product_of_three_numbers.md) |
| 836 | Rectangle Overlap | Easy | [View](./math-and-geometry/0836_rectangle_overlap.md) |
| 869 | Reordered Power of 2 | Medium | [View](./math-and-geometry/0869_reordered_power_of_2.md) |
| 1015 | Smallest Integer Divisible By K | Medium | [View](./math-and-geometry/1015_smallest_integer_divisible_by_k.md) |
| 1266 | Minimum Time Visiting All Points | Easy | [View](./math-and-geometry/1266_minimum_time_visiting_all_points.md) |
| 1291 | Sequential Digits | Medium | [View](./math-and-geometry/1291_sequential_digits.md) |
| 1295 | Find Numbers with Even Number of Digits | Easy | [View](./math-and-geometry/1295_find_numbers_with_even_number_of_digits.md) |
| 1304 | Find N Unique Integers Sum up to Zero | Easy | [View](./math-and-geometry/1304_find_n_unique_integers_sum_up_to_zero.md) |
| 1317 | Convert Integer to the Sum of Two No-Zero Integers | Easy | [View](./math-and-geometry/1317_convert_integer_to_the_sum_of_two_no_zero_integers.md) |
| 1344 | Angle Between Hands of a Clock | Medium | [View](./math-and-geometry/1344_angle_between_hands_of_a_clock.md) |
| 1390 | Four Divisors | Medium | [View](./math-and-geometry/1390_four_divisors.md) |
| 1399 | Count Largest Group | Easy | [View](./math-and-geometry/1399_count_largest_group.md) |
| 1518 | Water Bottles | Easy | [View](./math-and-geometry/1518_water_bottles.md) |
| 1523 | Count Odd Numbers in an Interval Range | Easy | [View](./math-and-geometry/1523_count_odd_numbers_in_an_interval_range.md) |
| 1716 | Calculate Money in Leetcode Bank | Easy | [View](./math-and-geometry/1716_calculate_money_in_leetcode_bank.md) |
| 1780 | Check if Number is a Sum of Powers of Three | Medium | [View](./math-and-geometry/1780_check_if_number_is_a_sum_of_powers_of_three.md) |
| 1840 | Maximum Building Height | Hard | [View](./math-and-geometry/1840_maximum_building_height.md) |
| 1922 | Count Good Numbers | Medium | [View](./math-and-geometry/1922_count_good_numbers.md) |
| 1925 | Count Square Sum Triples | Easy | [View](./math-and-geometry/1925_count_square_sum_triples.md) |
| 1927 | Sum Game | Medium | [View](./math-and-geometry/1927_sum_game.md) |
| 1979 | Find Greatest Common Divisor of Array | Easy | [View](./math-and-geometry/1979_find_greatest_common_divisor_of_array.md) |
| 2029 | Stone Game IX | Medium | [View](./math-and-geometry/2029_stone_game_ix.md) |
| 2048 | Next Greater Numerically Balanced Number | Medium | [View](./math-and-geometry/2048_next_greater_numerically_balanced_number.md) |
| 2169 | Count Operations to Obtain Zero | Easy | [View](./math-and-geometry/2169_count_operations_to_obtain_zero.md) |
| 2221 | Find Triangular Sum of an Array | Medium | [View](./math-and-geometry/2221_find_triangular_sum_of_an_array.md) |
| 2348 | Number of Zero-Filled Subarrays | Medium | [View](./math-and-geometry/2348_number_of_zero_filled_subarrays.md) |
| 2523 | Closest Prime Numbers in Range | Medium | [View](./math-and-geometry/2523_closest_prime_numbers_in_range.md) |
| 2579 | Count Total Number of Colored Cells | Medium | [View](./math-and-geometry/2579_count_total_number_of_colored_cells.md) |
| 2654 | Minimum Number of Operations to Make All Array Elements Equal to 1 | Medium | [View](./math-and-geometry/2654_minimum_number_of_operations_to_make_all_array_elements_equal_to_1.md) |
| 2843 | Count Symmetric Integers | Easy | [View](./math-and-geometry/2843_count_symmetric_integers.md) |
| 2894 | Divisible and Non-Divisible Sums Difference | Easy | [View](./math-and-geometry/2894_divisible_and_non_divisible_sums_difference.md) |
| 2929 | Distribute Candies Among Children II | Medium | [View](./math-and-geometry/2929_distribute_candies_among_children_ii.md) |
| 3000 | Maximum Area of Longest Diagonal Rectangle | Easy | [View](./math-and-geometry/3000_maximum_area_of_longest_diagonal_rectangle.md) |
| 3021 | Alice and Bob Playing Flower Game | Medium | [View](./math-and-geometry/3021_alice_and_bob_playing_flower_game.md) |
| 3024 | Type of Triangle | Easy | [View](./math-and-geometry/3024_type_of_triangle.md) |
| 3025 | Find the Number of Ways to Place People I | Medium | [View](./math-and-geometry/3025_find_the_number_of_ways_to_place_people_i.md) |
| 3027 | Find the Number of Ways to Place People II | Hard | [View](./math-and-geometry/3027_find_the_number_of_ways_to_place_people_ii.md) |
| 3100 | Water Bottles II | Medium | [View](./math-and-geometry/3100_water_bottles_ii.md) |
| 3272 | Find the Count of Good Integers | Hard | [View](./math-and-geometry/3272_find_the_count_of_good_integers.md) |
| 3300 | Minimum Element After Replacement With Digit Sum | Easy | [View](./math-and-geometry/3300_minimum_element_after_replacement_with_digit_sum.md) |
| 3345 | Smallest Divisible Digit Product I | Easy | [View](./math-and-geometry/3345_smallest_divisible_digit_product_i.md) |
| 3405 | Count the Number of Arrays with K Matching Adjacent Elements | Hard | [View](./math-and-geometry/3405_count_the_number_of_arrays_with_k_matching_adjacent_elements.md) |
| 3432 | Count Partitions with Even Sum Difference | Easy | [View](./math-and-geometry/3432_count_partitions_with_even_sum_difference.md) |
| 3495 | Minimum Operations to Make Binary Array Elements Equal to One I | Medium | [View](./math-and-geometry/3495_minimum_operations_to_make_binary_array_elements_equal_to_one_i.md) |
| 3516 | Find Closest Person | Easy | [View](./math-and-geometry/3516_find_closest_person.md) |
| 3531 | Count Covered Buildings | Medium | [View](./math-and-geometry/3531_count_covered_buildings.md) |
| 3536 | Maximum Product of Two Digits | Easy | [View](./math-and-geometry/3536_maximum_product_of_two_digits.md) |
| 3577 | Count the Number of Computer Unlocking Permutations | Medium | [View](./math-and-geometry/3577_count_the_number_of_computer_unlocking_permutations.md) |
| 3622 | Check Divisibility by Digit Sum and Product | Easy | [View](./math-and-geometry/3622_check_divisibility_by_digit_sum_and_product.md) |
| 3623 | Count Number of Trapezoids II | Hard | [View](./math-and-geometry/3623_count_number_of_trapezoids_ii.md) |
| 3653 | Find the Count of Good Integers | Hard | [View](./math-and-geometry/3653_find_the_count_of_good_integers.md) |
| 3658 | GCD of Odd and Even Sums | Easy | [View](./math-and-geometry/3658_gcd_of_odd_and_even_sums.md) |
| 3751 | Total Waviness | Medium | [View](./math-and-geometry/3751_total_waviness.md) |
| 3753 | Total Waviness of Numbers in Range II | Hard | [View](./math-and-geometry/3753_total_waviness_of_numbers_in_range_ii.md) |
| 3754 | Concatenate Non-Zero Digits and Multiply by Sum I | Easy | [View](./math-and-geometry/3754_concatenate_non_zero_digits_and_multiply_by_sum_i.md) |
| 3870 | Count Commas in Range | Easy | [View](./math-and-geometry/3870_count_commas_in_range.md) |
| 3871 | Count Commas in Range II | Medium | [View](./math-and-geometry/3871_count_commas_in_range_ii.md) |
| 3875 | Construct Uniform Parity Array I | Easy | [View](./math-and-geometry/3875_construct_uniform_parity_array_i.md) |
| 3876 | Construct Uniform Parity Array II | Medium | [View](./math-and-geometry/3876_construct_uniform_parity_array_ii.md) |

### Strings

_42 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 38 | Count and Say | Medium | [View](./strings/0038_count_and_say.md) |
| 166 | Fraction to Recurring Decimal | Medium | [View](./strings/0166_fraction_to_recurring_decimal.md) |
| 657 | Robot Return to Origin | Easy | [View](./strings/0657_robot_return_to_origin.md) |
| 761 | Special Binary String | Hard | [View](./strings/0761_special_binary_string.md) |
| 796 | Rotate String | Easy | [View](./strings/0796_rotate_string.md) |
| 944 | Delete Columns to Make Sorted | Easy | [View](./strings/0944_delete_columns_to_make_sorted.md) |
| 966 | Vowel Spellchecker | Medium | [View](./strings/0966_vowel_spellchecker.md) |
| 1189 | Maximum Number of Balloons | Easy | [View](./strings/1189_maximum_number_of_balloons.md) |
| 1513 | Number of Substrings With Only 1s | Medium | [View](./strings/1513_number_of_substrings_with_only_1s.md) |
| 1545 | Find Kth Bit in Nth Binary String | Medium | [View](./strings/1545_find_kth_bit_in_nth_binary_string.md) |
| 1758 | Minimum Changes to Make Alternating Binary String | Easy | [View](./strings/1758_minimum_changes_to_make_alternating_binary_string.md) |
| 1784 | Check if Binary String Has at Most One Segment of Ones | Easy | [View](./strings/1784_check_if_binary_string_has_at_most_one_segment_of_ones.md) |
| 1935 | Maximum Number of Words You Can Type | Easy | [View](./strings/1935_maximum_number_of_words_you_can_type.md) |
| 1957 | Delete Characters to Make Fancy String | Easy | [View](./strings/1957_delete_characters_to_make_fancy_string.md) |
| 1967 | Number of Strings That Appear as Substrings in Word | Easy | [View](./strings/1967_number_of_strings_that_appear_as_substrings_in_word.md) |
| 2011 | Final Value of Variable After Performing Operations | Easy | [View](./strings/2011_final_value_of_variable_after_performing_operations.md) |
| 2081 | Sum of k-Mirror Numbers | Hard | [View](./strings/2081_sum_of_k_mirror_numbers.md) |
| 2138 | Divide a String Into Groups of Size k | Easy | [View](./strings/2138_divide_a_string_into_groups_of_size_k.md) |
| 2213 | Longest Substring of One Repeating Character | Hard | [View](./strings/2213_longest_substring_of_one_repeating_character.md) |
| 2264 | Largest 3-Same-Digit Number in String | Easy | [View](./strings/2264_largest_3_same_digit_number_in_string.md) |
| 2273 | Find Resultant Array After Removing Anagrams | Easy | [View](./strings/2273_find_resultant_array_after_removing_anagrams.md) |
| 2452 | Words Within Two Edits of Dictionary | Medium | [View](./strings/2452_words_within_two_edits_of_dictionary.md) |
| 2785 | Sort Vowels in a String | Medium | [View](./strings/2785_sort_vowels_in_a_string.md) |
| 2833 | Furthest Point From Origin | Easy | [View](./strings/2833_furthest_point_from_origin.md) |
| 2942 | Find Words Containing Character | Easy | [View](./strings/2942_find_words_containing_character.md) |
| 3120 | Count the Number of Special Characters I | Easy | [View](./strings/3120_count_the_number_of_special_characters_i.md) |
| 3121 | Count the Number of Special Characters II | Medium | [View](./strings/3121_count_the_number_of_special_characters_ii.md) |
| 3136 | Valid Word | Easy | [View](./strings/3136_valid_word.md) |
| 3227 | Vowels Game in a String | Medium | [View](./strings/3227_vowels_game_in_a_string.md) |
| 3330 | Find the Original Typed String I | Easy | [View](./strings/3330_find_the_original_typed_string_i.md) |
| 3442 | Maximum Difference Between Even and Odd Frequency I | Easy | [View](./strings/3442_maximum_difference_between_even_and_odd_frequency_i.md) |
| 3499 | Maximize Active Section with Trade I | Medium | [View](./strings/3499_maximize_active_section_with_trade_i.md) |
| 3501 | Maximize Active Section with Trade II | Hard | [View](./strings/3501_maximize_active_section_with_trade_ii.md) |
| 3517 | Smallest Palindromic Rearrangement I | Medium | [View](./strings/3517_smallest_palindromic_rearrangement_i.md) |
| 3518 | Smallest Palindromic Rearrangement II | Hard | [View](./strings/3518_smallest_palindromic_rearrangement_ii.md) |
| 3541 | Find Most Frequent Vowel and Consonant | Easy | [View](./strings/3541_find_most_frequent_vowel_and_consonant.md) |
| 3612 | Process String with Special Operations I | Medium | [View](./strings/3612_process_string_with_special_operations_i.md) |
| 3614 | Process String with Special Operations II | Hard | [View](./strings/3614_process_string_with_special_operations_ii.md) |
| 3756 | Concatenate Non-Zero Digits and Multiply by Sum II | Medium | [View](./strings/3756_concatenate_non_zero_digits_and_multiply_by_sum_ii.md) |
| 3761 | Maximum and Minimum Sums of At Most Size K Subsequences | Medium | [View](./strings/3761_maximum_and_minimum_sums_of_at_most_size_k_subsequences.md) |
| 3783 | Find the Index of Permutation | Easy | [View](./strings/3783_find_the_index_of_permutation.md) |
| 3838 | Weighted Word Mapping | Easy | [View](./strings/3838_weighted_word_mapping.md) |

### Matrix / Grid

_28 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 36 | Valid Sudoku | Medium | [View](./matrix/0036_valid_sudoku.md) |
| 48 | Rotate Image | Medium | [View](./matrix/0048_rotate_image.md) |
| 73 | Set Matrix Zeroes | Medium | [View](./matrix/0073_set_matrix_zeroes.md) |
| 417 | Pacific Atlantic Water Flow | Medium | [View](./matrix/0417_pacific_atlantic_water_flow.md) |
| 835 | Image Overlap | Medium | [View](./matrix/0835_image_overlap.md) |
| 840 | Magic Squares In Grid | Medium | [View](./matrix/0840_magic_squares_in_grid.md) |
| 909 | Snakes and Ladders | Medium | [View](./matrix/0909_snakes_and_ladders.md) |
| 1260 | Shift 2D Grid | Easy | [View](./matrix/1260_shift_2d_grid.md) |
| 1391 | Check if There is a Valid Path in a Grid | Medium | [View](./matrix/1391_check_if_there_is_a_valid_path_in_a_grid.md) |
| 1582 | Special Positions in a Binary Matrix | Easy | [View](./matrix/1582_special_positions_in_a_binary_matrix.md) |
| 1625 | Lexicographically Smallest String After Applying Operations | Medium | [View](./matrix/1625_lexicographically_smallest_string_after_applying_operations.md) |
| 1861 | Rotating the Box | Medium | [View](./matrix/1861_rotating_the_box.md) |
| 1878 | Get Biggest Three Rhombus Sums in a Grid | Medium | [View](./matrix/1878_get_biggest_three_rhombus_sums_in_a_grid.md) |
| 1886 | Determine Whether Matrix Can Be Obtained By Rotation | Easy | [View](./matrix/1886_determine_whether_matrix_can_be_obtained_by_rotation.md) |
| 2033 | Minimum Operations to Make a Uni-Value Grid | Medium | [View](./matrix/2033_minimum_operations_to_make_a_uni_value_grid.md) |
| 2033 | Minimum Operations to Make a Uni-Value Grid | Medium | [View](./matrix/2033_minimum_operations_to_make_a_uni_value_grid_v2.md) |
| 2075 | Decode the Slanted Ciphertext | Medium | [View](./matrix/2075_decode_the_slanted_ciphertext.md) |
| 2125 | Number of Laser Beams in a Bank | Medium | [View](./matrix/2125_number_of_laser_beams_in_a_bank.md) |
| 2257 | Count Unguarded Cells in the Grid | Medium | [View](./matrix/2257_count_unguarded_cells_in_the_grid.md) |
| 2536 | Increment Submatrices by One | Medium | [View](./matrix/2536_increment_submatrices_by_one.md) |
| 2906 | Construct Product Matrix | Medium | [View](./matrix/2906_construct_product_matrix.md) |
| 2965 | Find Missing and Repeated Values | Easy | [View](./matrix/2965_find_missing_and_repeated_values.md) |
| 3070 | Count Submatrices with Top-Left Element and Sum Less Than k | Medium | [View](./matrix/3070_count_submatrices_with_top_left_element_and_sum_less_than_k.md) |
| 3195 | Find the Minimum Area to Cover All Ones I | Easy | [View](./matrix/3195_find_the_minimum_area_to_cover_all_ones_i.md) |
| 3197 | Find the Minimum Area to Cover All Ones II | Hard | [View](./matrix/3197_find_the_minimum_area_to_cover_all_ones_ii.md) |
| 3337 | Total Characters in String After Transformations II | Hard | [View](./matrix/3337_total_characters_in_string_after_transformations_ii.md) |
| 3446 | Sort Matrix by Diagonals | Medium | [View](./matrix/3446_sort_matrix_by_diagonals.md) |
| 3546 | Equal Sum Grid Partition I | Medium | [View](./matrix/3546_equal_sum_grid_partition_i.md) |

### Design

_9 problems_

| # | Problem | Difficulty | Solution |
|---|---------|------------|----------|
| 1622 | Fancy Sequence | Hard | [View](./design/1622_fancy_sequence.md) |
| 1865 | Finding Pairs With a Certain Sum | Medium | [View](./design/1865_finding_pairs_with_a_certain_sum.md) |
| 1912 | Design Movie Rental System | Hard | [View](./design/1912_design_movie_rental_system.md) |
| 1948 | Delete Duplicate Folders in System | Hard | [View](./design/1948_delete_duplicate_folders_in_system.md) |
| 2043 | Simple Bank System | Medium | [View](./design/2043_simple_bank_system.md) |
| 2353 | Design a Food Rating System | Medium | [View](./design/2353_design_a_food_rating_system.md) |
| 3408 | Design Task Manager | Medium | [View](./design/3408_design_task_manager.md) |
| 3484 | Design Spreadsheet | Medium | [View](./design/3484_design_spreadsheet.md) |
| 3508 | Implement Router | Medium | [View](./design/3508_implement_router.md) |
