```
-- phpMyAdmin SQL Dump
-- version 4.7.4
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1
-- Generation Time: Jun 24, 2018 at 11:51 AM
-- Server version: 10.1.30-MariaDB
-- PHP Version: 7.2.1

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `crs`
--

-- --------------------------------------------------------

--
-- Table structure for table `colleges`
--

CREATE TABLE `colleges` (
  `collegeId` int(11) NOT NULL,
  `code` varchar(10) NOT NULL,
  `name` varchar(250) NOT NULL,
  `address` varchar(250) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `colleges`
--

INSERT INTO `colleges` (`collegeId`, `code`, `name`, `address`, `timestamp`) VALUES
(4, 'REC', 'Raghu Engg', '', '2018-06-24 09:19:21');

-- --------------------------------------------------------

--
-- Table structure for table `companies`
--

CREATE TABLE `companies` (
  `companyId` int(11) NOT NULL,
  `name` varchar(250) NOT NULL,
  `address` varchar(250) NOT NULL,
  `code` varchar(10) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `companies`
--

INSERT INTO `companies` (`companyId`, `name`, `address`, `code`, `timestamp`) VALUES
(24, 'androidhive', 'Door Number:410,Hyderbad', '0', '2018-06-24 07:51:44'),
(25, 'androidhive', 'Door Number:410,Hyderbad', 'REC', '2018-06-24 07:52:16'),
(27, 'androidhive', 'Door Number:410,Hyderbad', 'RIT', '2018-06-24 07:52:43'),
(29, 'androidhive', 'Door Number:410,Hyderbad', 'RITN', '2018-06-24 08:52:43');

-- --------------------------------------------------------

--
-- Table structure for table `jobs`
--

CREATE TABLE `jobs` (
  `jobId` int(11) NOT NULL,
  `title` varchar(250) NOT NULL,
  `skills` varchar(250) NOT NULL,
  `companyId` int(11) NOT NULL,
  `code` varchar(10) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `jobs`
--

INSERT INTO `jobs` (`jobId`, `title`, `skills`, `companyId`, `code`, `timestamp`) VALUES
(2, 'Jr Android Developer', 'Android, Java, JSON, REST', 24, '5s2qi6u4ig', '2018-06-24 09:31:09'),
(3, 'Jr Android Developer', 'Android, Java, JSON, REST', 24, '7jf1bx9jb7', '2018-06-24 09:31:18'),
(4, 'Jr Android Developer', 'Android, Java, JSON, REST', 24, '8uqbmcipl3', '2018-06-24 09:31:27'),
(5, 'Jr Android Developer', 'Android, Java, JSON, REST', 24, 'l3akw8pa94', '2018-06-24 09:31:29'),
(6, 'Jr iOS Developer', 'Android, Java, JSON, REST', 25, 'gfyqrzbpjz', '2018-06-24 09:31:41'),
(7, 'Jr iOS Developer', 'Android, Java, JSON, REST', 25, 'jxe63x1ehh', '2018-06-24 09:31:43'),
(9, 'Jr iOS Developer', 'Android, Java, JSON, REST', 25, '9uszlrw55c', '2018-06-24 09:31:51');

-- --------------------------------------------------------

--
-- Table structure for table `users`
--

CREATE TABLE `users` (
  `userId` int(11) NOT NULL,
  `name` varchar(250) NOT NULL,
  `email` varchar(250) NOT NULL,
  `type` int(1) NOT NULL,
  `rollNumber` varchar(10) NOT NULL,
  `collegeId` int(11) NOT NULL,
  `encrypted_password` varchar(80) NOT NULL,
  `salt` varchar(10) NOT NULL,
  `apiKey` varchar(250) NOT NULL,
  `timestamp` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

--
-- Dumping data for table `users`
--

INSERT INTO `users` (`userId`, `name`, `email`, `type`, `rollNumber`, `collegeId`, `encrypted_password`, `salt`, `apiKey`, `timestamp`) VALUES
(30, 'Ravi', 'ravi@gmail.com', 0, '03030IAKKS', 4, '', '', '', '2018-06-24 09:19:30');

--
-- Indexes for dumped tables
--

--
-- Indexes for table `colleges`
--
ALTER TABLE `colleges`
  ADD PRIMARY KEY (`collegeId`),
  ADD UNIQUE KEY `code` (`code`);

--
-- Indexes for table `companies`
--
ALTER TABLE `companies`
  ADD PRIMARY KEY (`companyId`),
  ADD UNIQUE KEY `code` (`code`);

--
-- Indexes for table `jobs`
--
ALTER TABLE `jobs`
  ADD PRIMARY KEY (`jobId`),
  ADD UNIQUE KEY `code` (`code`),
  ADD KEY `companyId` (`companyId`);

--
-- Indexes for table `users`
--
ALTER TABLE `users`
  ADD PRIMARY KEY (`userId`),
  ADD UNIQUE KEY `rollNumber` (`rollNumber`),
  ADD UNIQUE KEY `email` (`email`),
  ADD KEY `collegeId` (`collegeId`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `companies`
--
ALTER TABLE `companies`
  MODIFY `companyId` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=30;

--
-- AUTO_INCREMENT for table `jobs`
--
ALTER TABLE `jobs`
  MODIFY `jobId` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;

--
-- AUTO_INCREMENT for table `users`
--
ALTER TABLE `users`
  MODIFY `userId` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=31;

--
-- Constraints for dumped tables
--

--
-- Constraints for table `jobs`
--
ALTER TABLE `jobs`
  ADD CONSTRAINT `jobs_ibfk_1` FOREIGN KEY (`companyId`) REFERENCES `companies` (`companyId`) ON DELETE CASCADE ON UPDATE CASCADE;

--
-- Constraints for table `users`
--
ALTER TABLE `users`
  ADD CONSTRAINT `users_ibfk_1` FOREIGN KEY (`collegeId`) REFERENCES `colleges` (`collegeId`) ON DELETE CASCADE ON UPDATE CASCADE;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```