# Configuration Guide

## Introduction
Save System Wrapper (SSW) can be configured via SMConfig scriptable object. To Access it you can use Tools/SaveSystem/Settings.
SSW logic based on currently selected SaveModule wich is an implementation of specific save system. By default you'll have PlayerPrefs Save Module active, but you can replace it in settings by your implementation.

Additionally you have ability to set default save file name and option to use backups if save or load operation attempt failed.