import 'dart:js_interop';
import 'package:flutter/material.dart';

@JS('window.speechSynthesis')
external JSObject? get _speechSynthesis;

@JS('SpeechSynthesisUtterance')
external JSObject _createUtterance(String text);

extension on JSObject {
  external set lang(String value);
  external set rate(double value);
  external void speak(JSObject utterance);
  external void cancel();
}

void main() {
  runApp(const HomeAndPlanApp());
}

enum PlanFilter { all, active, completed }

class ClassWorkQuestion {
  const ClassWorkQuestion({
    required this.question,
    required this.options,
    required this.correctIndex,
  });

  final String question;
  final List<String> options;
  final int correctIndex;

  String get correctAnswer => options[correctIndex];
}

class CourseType {
  const CourseType({
    required this.title,
    required this.subtitle,
    required this.contentText,
    required this.classWork,
    required this.level,
    required this.icon,
    required this.defaultCategory,
  });

  final String title;
  final String subtitle;
  final String contentText;
  final List<ClassWorkQuestion> classWork;
  final String level;
  final IconData icon;
  final String defaultCategory;
}

class WeeklyLesson {
  const WeeklyLesson({
    required this.dayName,
    required this.lessonTitle,
    required this.topicSummary,
    required this.courseTitle,
  });

  final String dayName;
  final String lessonTitle;
  final String topicSummary;
  final String courseTitle;
}

class MonthlyLesson {
  const MonthlyLesson({
    required this.weekLabel,
    required this.lessonTitle,
    required this.topicSummary,
    required this.courseTitle,
  });

  final String weekLabel;
  final String lessonTitle;
  final String topicSummary;
  final String courseTitle;
}

class HomeAndPlanApp extends StatelessWidget {
  const HomeAndPlanApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Home, Plan & Course App',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF0F766E)),
        useMaterial3: true,
      ),
      home: const MainNavigationShell(),
    );
  }
}

class PlanItem {
  PlanItem({
    required this.title,
    required this.category,
    this.courseTitle,
    this.dueDate,
    this.dueTime,
    this.isDone = false,
  });

  final String title;
  final String category;
  final String? courseTitle;
  final DateTime? dueDate;
  final TimeOfDay? dueTime;
  bool isDone;
}

class MainNavigationShell extends StatefulWidget {
  const MainNavigationShell({super.key});

  @override
  State<MainNavigationShell> createState() => _MainNavigationShellState();
}

class _MainNavigationShellState extends State<MainNavigationShell> {
  // 0 = Home ገጽ, 1 = Plan ገጽ, 2 = Course ገጽ
  int _selectedIndex = 0;
  bool _isSpeaking = false;

  String? _selectedCourseTitle;
  PlanItem? _selectedPlanForCourse;

  // አንድ ጊዜ ብቻ የተመረጠ ምላሽ index (ከተመረጠ በኋላ አይቀየርም)
  final Map<String, int> _selectedAnswers = {};

  // በራሱ (Auto Save) የሚቀመጥ የ Mark ውጤት (ትክክለኛ መልሶች ብዛት)
  final Map<String, int> _savedMarks = {};

  final List<CourseType> _courses = const [
    CourseType(
      title: 'Flutter & Dart መሰረታዊ',
      subtitle: 'የሞባይል እና የድረ-ገጽ UI ግንባታ፣ Widgets እና State Management',
      contentText:
          'Flutter በ Google የተሰራ ፍሬምወርክ ሲሆን በአንድ የ Dart ኮድ ለ Android፣ iOS፣ Web እና Desktop መተግበሪያዎችን ለመስራት ያስችላል።\n\n'
          'ዋና መሰረታዊ ነጥቦች：\n'
          '1. Widget ሁሉ ነገር ነው：አዝራር፣ ጽሑፍ፣ ዝርዝር እና አቀማመጥ ሁሉ Widgets ናቸው።\n'
          '2. StatelessWidget vs StatefulWidget：የማይለዋወጥ UI ለ Stateless፣ የሚቀያየር ሁኔታ (State) ያለው UI ደግሞ ለ Stateful ይጠቅማል።\n'
          '3. Layout Widgets：Column (በአቀባዊ)፣ Row (በአግድም) እና ListView (ተንሸራታች ዝርዝር) በስፋት ይሰራሉ።',
      classWork: [
        ClassWorkQuestion(
          question: 'በጽሑፉ መሰረት በ Flutter ውስጥ "ሁሉ ነገር" ምንድን ነው?',
          options: ['Widget', 'Database', 'Browser'],
          correctIndex: 0,
        ),
        ClassWorkQuestion(
          question: 'በአቀባዊ (Vertical) ለመደርደር የሚጠቅመው Layout Widget የትኛው ነው?',
          options: ['Row', 'Column', 'Checkbox'],
          correctIndex: 1,
        ),
      ],
      level: 'ጀማሪ',
      icon: Icons.phone_android,
      defaultCategory: 'ትምህርት',
    ),
    CourseType(
      title: 'Web Development (HTML, CSS, JS)',
      subtitle: 'ዘመናዊ ድረ-ገጾችን መንደፍ እና ኢንተራክቲቭ ማድረግ',
      contentText:
          'የድረ-ገጽ ልማት (Web Development) ሶስት ዋና መሰረቶች አሉት：\n\n'
          '• HTML：የገጹን መዋቅር (ርዕስ፣ አንቀጽ፣ ምስል፣ ቅጽ) ይወስናል።\n'
          '• CSS：ቀለም፣ ቅርጸ-ቁምፊ (Font)፣ ክፍተት እና የተለያዩ ስክሪኖች ላይ የሚስማማ (Responsive) ዲዛይን ይሰጣል።\n'
          '• JavaScript：ገጹን ህያው እና ምላሽ ሰጪ (Interactive) ያደርጋል።',
      classWork: [
        ClassWorkQuestion(
          question: 'የገጹን መዋቅር (ርዕስ፣ አንቀጽ፣ ምስል፣ ቅጽ) የሚወስነው የትኛው ነው?',
          options: ['CSS', 'HTML', 'SQL'],
          correctIndex: 1,
        ),
        ClassWorkQuestion(
          question: 'ቀለም፣ ቅርጸ-ቁምፊ እና Responsive ዲዛይን የሚሰጠው የትኛው ነው?',
          options: ['CSS', 'HTML', 'REST API'],
          correctIndex: 0,
        ),
      ],
      level: 'ጀማሪ - መካከለኛ',
      icon: Icons.web,
      defaultCategory: 'ትምህርት',
    ),
    CourseType(
      title: 'Database & Backend APIs',
      subtitle: 'መረጃ ማከማቻ (SQL/NoSQL) እና REST API ግንኙነቶች',
      contentText:
          'Backend እና Database መተግበሪያዎች መረጃን በአስተማማኝ ሁኔታ እንዲያከማቹ እና እንዲያጋሩ ያግዛሉ።\n\n'
          '• Database：መረጃዎችን በጠረጴዛ (Relational/SQL) ወይም በሰነድ/JSON (NoSQL) መልክ ያስቀምጣል።\n'
          '• REST API：Frontend/Mobile መተግበሪያ ከሰርቨር ጋር በ GET፣ POST፣ PUT እና DELETE ጥያቄዎች እንዲነጋገር ያደርጋል።',
      classWork: [
        ClassWorkQuestion(
          question: 'መረጃዎችን በጠረጴዛ ወይም በ JSON መልክ የሚያስቀምጠው የትኛው ነው?',
          options: ['Database', 'CSS', 'Widget'],
          correctIndex: 0,
        ),
        ClassWorkQuestion(
          question: 'ከ REST API ጥያቄዎች ውስጥ በጽሑፉ የተጠቀሱት የትኞቹ ናቸው?',
          options: ['GET, POST, PUT, DELETE', 'IF, ELSE, FOR', 'ROW, COLUMN'],
          correctIndex: 0,
        ),
      ],
      level: 'መካከለኛ',
      icon: Icons.storage,
      defaultCategory: 'ሥራ',
    ),
    CourseType(
      title: 'UI/UX Design & Prototyping',
      subtitle: 'የተጠቃሚ ተሞክሮ (UX)፣ Wireframe እና ቀላል ዲዛይን መርሆዎች',
      contentText:
          'ጥሩ ዲዛይን ተጠቃሚዎች መተግበሪያውን በቀላሉ እና በደስታ እንዲጠቀሙ ያደርጋል።\n\n'
          '• UX (User Experience)：የተጠቃሚውን ጉዞ (User Flow) እና ቀላልነት ያጠናል።\n'
          '• UI (User Interface)：የቀለም ንጽጽር (Contrast)፣ ግልጽ ጽሑፍ እና ወጥ የሆነ ዲዛይን ያካትታል።',
      classWork: [
        ClassWorkQuestion(
          question: 'የተጠቃሚውን ጉዞ (User Flow) እና ቀላልነት የሚያጠናው የትኛው ነው?',
          options: ['UX (User Experience)', 'Database', 'HTTP'],
          correctIndex: 0,
        ),
      ],
      level: 'ሁሉም ደረጃ',
      icon: Icons.design_services,
      defaultCategory: 'ግላዊ',
    ),
  ];

  // በ Home ውስጥ የተቀመጠ የሳምንቱ ትምህርት (ሰኞ - እሁድ)
  final List<WeeklyLesson> _weeklyLessons = const [
    WeeklyLesson(
      dayName: 'ሰኞ',
      lessonTitle: 'Widget መሰረታዊ እና Stateless vs Stateful',
      topicSummary: 'በ Flutter ውስጥ የ UI መሰረታዊ ክፍሎች እና State አጠቃቀም',
      courseTitle: 'Flutter & Dart መሰረታዊ',
    ),
    WeeklyLesson(
      dayName: 'ማክሰኞ',
      lessonTitle: 'Layout Widgets (Row, Column, ListView)',
      topicSummary: 'ንጥረ ነገሮችን በአግድም፣ በአቀባዊ እና በዝርዝር ማደራጀት',
      courseTitle: 'Flutter & Dart መሰረታዊ',
    ),
    WeeklyLesson(
      dayName: 'ረቡዕ',
      lessonTitle: 'HTML መዋቅር እና ቅጾች',
      topicSummary: 'የድረ-ገጽ ርዕስ፣ አንቀጽ፣ ምስል እና ቅጽ ግንባታ',
      courseTitle: 'Web Development (HTML, CSS, JS)',
    ),
    WeeklyLesson(
      dayName: 'ሐሙስ',
      lessonTitle: 'CSS ዲዛይን እና Responsive አቀማመጥ',
      topicSummary: 'ቀለም፣ ቅርጸ-ቁምፊ እና በተለያዩ ስክሪኖች የሚስማማ ዲዛይን',
      courseTitle: 'Web Development (HTML, CSS, JS)',
    ),
    WeeklyLesson(
      dayName: 'አርብ',
      lessonTitle: 'JavaScript ኢንተራክቲቭ ባህሪ',
      topicSummary: 'ድረ-ገጾችን ምላሽ ሰጪ እና ህያው ማድረግ',
      courseTitle: 'Web Development (HTML, CSS, JS)',
    ),
    WeeklyLesson(
      dayName: 'ቅዳሜ',
      lessonTitle: 'Database እና REST API (GET, POST, PUT, DELETE)',
      topicSummary: 'መረጃ ማከማቸት እና ከሰርቨር ጋር መገናኘት',
      courseTitle: 'Database & Backend APIs',
    ),
    WeeklyLesson(
      dayName: 'እሁድ',
      lessonTitle: 'UX User Flow እና UI ንጽጽር ክለሳ',
      topicSummary: 'የተጠቃሚ ጉዞ፣ Wireframe እና የሳምንቱ ትምህርት ክለሳ',
      courseTitle: 'UI/UX Design & Prototyping',
    ),
  ];

  // በ Home ውስጥ የተቀመጠ የወሩ ትምህርት (ሳምንት 1 - ሳምንት 4)
  final List<MonthlyLesson> _monthlyLessons = const [
    MonthlyLesson(
      weekLabel: 'ሳምንት 1',
      lessonTitle: 'Flutter & Dart መሰረታዊ እና UI ግንባታ',
      topicSummary: 'Widgets፣ Stateless/Stateful እና Layout አቀማመጥ',
      courseTitle: 'Flutter & Dart መሰረታዊ',
    ),
    MonthlyLesson(
      weekLabel: 'ሳምንት 2',
      lessonTitle: 'Web Development (HTML, CSS, JavaScript)',
      topicSummary: 'የድረ-ገጽ መዋቅር፣ ቅጥ እና ኢንተራክቲቭ ተግባራት',
      courseTitle: 'Web Development (HTML, CSS, JS)',
    ),
    MonthlyLesson(
      weekLabel: 'ሳምንት 3',
      lessonTitle: 'Database እና Backend REST APIs',
      topicSummary: 'መረጃ ማከማቻ እና GET, POST, PUT, DELETE ግንኙነት',
      courseTitle: 'Database & Backend APIs',
    ),
    MonthlyLesson(
      weekLabel: 'ሳምንት 4',
      lessonTitle: 'UI/UX Design፣ Prototyping እና ወርሃዊ ክለሳ',
      topicSummary: 'UX ጉዞ፣ UI ንጽጽር እና የወሩ ጠቅላላ ክለሳ',
      courseTitle: 'UI/UX Design & Prototyping',
    ),
  ];

  final TextEditingController _planController = TextEditingController();
  String _selectedCategory = 'ሥራ';
  PlanFilter _currentFilter = PlanFilter.all;
  DateTime? _selectedDate;
  TimeOfDay? _selectedTime;

  final List<String> _categories = ['ሥራ', 'ትምህርት', 'ግላዊ', 'ጤና'];

  final List<PlanItem> _plans = [
    PlanItem(
      title: 'Flutter & Dart መሰረታዊ ማጥናት',
      category: 'ትምህርት',
      courseTitle: 'Flutter & Dart መሰረታዊ',
      dueDate: DateTime(2026, 12, 1),
      dueTime: const TimeOfDay(hour: 9, minute: 30),
    ),
    PlanItem(
      title: 'የFlutter ፕሮጀክት መለማመድ',
      category: 'ትምህርት',
      courseTitle: 'Flutter & Dart መሰረታዊ',
      dueDate: DateTime(2026, 11, 30),
      dueTime: const TimeOfDay(hour: 16, minute: 0),
      isDone: true,
    ),
    PlanItem(
      title: 'Web Development (HTML, CSS, JS) ማጥናት',
      category: 'ትምህርት',
      courseTitle: 'Web Development (HTML, CSS, JS)',
      dueDate: DateTime(2026, 11, 30),
    ),
  ];

  @override
  void dispose() {
    _stopSpeaking();
    _planController.dispose();
    super.dispose();
  }

  void _openWeeklyLessonInCourse(WeeklyLesson lesson) {
    CourseType? matched;
    for (final c in _courses) {
      if (c.title == lesson.courseTitle) {
        matched = c;
        break;
      }
    }
    setState(() {
      _selectedCourseTitle = matched?.title;
      _selectedPlanForCourse = PlanItem(
        title: '${lesson.dayName}፡ ${lesson.lessonTitle}',
        category: 'ትምህርት',
        courseTitle: lesson.courseTitle,
      );
      _selectedIndex = 2;
    });
  }

  void _openMonthlyLessonInCourse(MonthlyLesson lesson) {
    CourseType? matched;
    for (final c in _courses) {
      if (c.title == lesson.courseTitle) {
        matched = c;
        break;
      }
    }
    setState(() {
      _selectedCourseTitle = matched?.title;
      _selectedPlanForCourse = PlanItem(
        title: '${lesson.weekLabel}፡ ${lesson.lessonTitle}',
        category: 'ትምህርት',
        courseTitle: lesson.courseTitle,
      );
      _selectedIndex = 2;
    });
  }

  int _calculateCurrentScore(CourseType course) {
    var score = 0;
    for (var i = 0; i < course.classWork.length; i++) {
      final chosen = _selectedAnswers['${course.title}_$i'];
      if (chosen != null && chosen == course.classWork[i].correctIndex) {
        score++;
      }
    }
    return score;
  }

  void _onSelectOptionAndAutoSave(CourseType course, String key, int optIdx) {
    setState(() {
      _selectedAnswers[key] = optIdx;
      _savedMarks[course.title] = _calculateCurrentScore(course);
    });
  }

  int get _totalSavedMarks =>
      _savedMarks.values.fold(0, (sum, value) => sum + value);

  int get _totalPossibleMarks =>
      _courses.fold(0, (sum, c) => sum + c.classWork.length);

  CourseType? _matchCourseForPlan(PlanItem plan) {
    if (plan.courseTitle != null) {
      for (final c in _courses) {
        if (c.title == plan.courseTitle) return c;
      }
    }
    for (final c in _courses) {
      if (plan.title.toLowerCase().contains(c.title.toLowerCase())) {
        return c;
      }
    }
    if (_selectedCourseTitle != null) {
      for (final c in _courses) {
        if (c.title == _selectedCourseTitle) return c;
      }
    }
    return null;
  }

  void _openPlanItemInCourse(PlanItem plan) {
    final matched = _matchCourseForPlan(plan);
    setState(() {
      _selectedPlanForCourse = plan;
      _selectedCourseTitle = matched?.title;
      _selectedIndex = 2;
    });
  }

  void _openCourseFromPlanButton() {
    final activePlan = _selectedPlanForCourse ??
        (_filteredPlans.isNotEmpty ? _filteredPlans.first : null);
    if (activePlan != null) {
      _openPlanItemInCourse(activePlan);
    } else {
      setState(() {
        _selectedPlanForCourse = null;
        _selectedIndex = 2;
      });
    }
  }

  void _stopSpeaking() {
    final synth = _speechSynthesis;
    if (synth != null) {
      try {
        synth.cancel();
      } catch (_) {}
    }
    if (mounted) {
      setState(() => _isSpeaking = false);
    }
  }

  void _speakPlans() {
    final synth = _speechSynthesis;
    if (synth == null) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('ይህ ብራውዘር የድምጽ ማንበብ (Speech) አይደግፍም።'),
        ),
      );
      return;
    }

    final visiblePlans = _filteredPlans;
    final String textToRead;

    if (visiblePlans.isEmpty) {
      textToRead = 'በዚህ ዝርዝር ውስጥ የሚነበብ ዕቅድ የለም።';
    } else {
      final buffer = StringBuffer(
        'የዕቅድ ዝርዝር። ጠቅላላ ${visiblePlans.length} ዕቅዶች አሉ። ',
      );
      for (var i = 0; i < visiblePlans.length; i++) {
        final plan = visiblePlans[i];
        final status = plan.isDone ? 'የተጠናቀቀ' : 'ቀሪ';
        buffer.write('ዕቅድ ${i + 1}፡ ${plan.title}። ሁኔታ፡ $status። ');
      }
      textToRead = buffer.toString();
    }

    try {
      synth.cancel();
      final utterance = _createUtterance(textToRead);
      utterance.lang = 'am-ET';
      utterance.rate = 0.95;
      synth.speak(utterance);
      setState(() => _isSpeaking = true);

      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('ዕቅዶቹ እየተነበቡ ነው...'),
          duration: Duration(seconds: 2),
        ),
      );
    } catch (_) {
      setState(() => _isSpeaking = false);
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(
          content: Text('ድምጽ ማንበብ አልተሳካም፤ እባክዎ የብራውዘር ድምጽ ያረጋግጡ።'),
        ),
      );
    }
  }

  void _openTab(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  void _selectCourseAndGoPlan(CourseType course) {
    setState(() {
      _selectedCourseTitle = course.title;
      _selectedCategory = course.defaultCategory;
      if (_planController.text.trim().isEmpty) {
        _planController.text = '${course.title} ማጥናት';
      }
      _selectedIndex = 1;
    });
  }

  Future<void> _pickDate() async {
    final now = DateTime.now();
    final picked = await showDatePicker(
      context: context,
      initialDate: _selectedDate ?? now,
      firstDate: DateTime(2020),
      lastDate: DateTime(2035),
    );
    if (picked != null) {
      setState(() => _selectedDate = picked);
    }
  }

  Future<void> _pickTime() async {
    final picked = await showTimePicker(
      context: context,
      initialTime: _selectedTime ?? TimeOfDay.now(),
    );
    if (picked != null) {
      setState(() => _selectedTime = picked);
    }
  }

  String _formatDate(DateTime date) {
    final day = date.day.toString().padLeft(2, '0');
    final month = date.month.toString().padLeft(2, '0');
    return '${date.year}/$month/$day';
  }

  String _formatTime(BuildContext context, TimeOfDay time) {
    return time.format(context);
  }

  String _buildDateAndTimeText(BuildContext context, PlanItem plan) {
    final parts = <String>[];
    if (plan.dueDate != null) {
      parts.add('ቀን፡ ${_formatDate(plan.dueDate!)}');
    }
    if (plan.dueTime != null) {
      parts.add('ሰዓት፡ ${_formatTime(context, plan.dueTime!)}');
    }
    return parts.isEmpty ? 'ቀንና ሰዓት አልተመረጠም' : parts.join('  •  ');
  }

  void _addPlan() {
    final text = _planController.text.trim();
    if (text.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('እባክዎ መጀመሪያ የዕቅዱን ርዕስ ያስገቡ')),
      );
      return;
    }

    CourseType? matchedCourse;
    for (final c in _courses) {
      if (text.toLowerCase().contains(c.title.toLowerCase()) ||
          (_selectedCourseTitle != null && c.title == _selectedCourseTitle)) {
        matchedCourse = c;
        break;
      }
    }

    final newPlan = PlanItem(
      title: text,
      category: _selectedCategory,
      courseTitle: matchedCourse?.title,
      dueDate: _selectedDate,
      dueTime: _selectedTime,
    );

    setState(() {
      _plans.insert(0, newPlan);
      _selectedPlanForCourse = newPlan;
      _planController.clear();
      _selectedDate = null;
      _selectedTime = null;
    });
  }

  void _togglePlan(PlanItem plan) {
    setState(() {
      plan.isDone = !plan.isDone;
    });
  }

  void _deletePlan(PlanItem plan) {
    setState(() {
      _plans.remove(plan);
      if (_selectedPlanForCourse == plan) {
        _selectedPlanForCourse = _plans.isNotEmpty ? _plans.first : null;
      }
    });
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text('"${plan.title}" ተሰርዟል'),
        duration: const Duration(seconds: 2),
      ),
    );
  }

  List<PlanItem> get _filteredPlans {
    switch (_currentFilter) {
      case PlanFilter.all:
        return _plans;
      case PlanFilter.active:
        return _plans.where((p) => !p.isDone).toList();
      case PlanFilter.completed:
        return _plans.where((p) => p.isDone).toList();
    }
  }

  String _currentTitle() {
    switch (_selectedIndex) {
      case 0:
        return 'መነሻ (Home)';
      case 1:
        return 'ዕቅድ መያዣ (Plan)';
      default:
        return 'የተመረጠ ኮርስ (Course)';
    }
  }

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
    final completedCount = _plans.where((p) => p.isDone).length;
    final activeCount = _plans.length - completedCount;

    return Scaffold(
      appBar: AppBar(
        backgroundColor: colors.primaryContainer,
        title: Text(_currentTitle()),
        actions: [
          TextButton.icon(
            onPressed: () => _openTab(0),
            icon: const Icon(Icons.home),
            label: const Text('Home'),
          ),
          TextButton.icon(
            onPressed: () => _openTab(1),
            icon: const Icon(Icons.assignment),
            label: const Text('Plan'),
          ),
          Padding(
            padding: const EdgeInsets.only(right: 12),
            child: FilledButton.icon(
              onPressed: _openCourseFromPlanButton,
              icon: const Icon(Icons.school),
              label: const Text('Course'),
            ),
          ),
        ],
      ),
      body: _selectedIndex == 0
          ? _buildHomeView(context, completedCount, activeCount)
          : _selectedIndex == 1
              ? _buildPlanView(context, completedCount, activeCount)
              : _buildSelectedCourseOnlyView(context),
      bottomNavigationBar: NavigationBar(
        selectedIndex: _selectedIndex,
        onDestinationSelected: (idx) {
          if (idx == 2) {
            _openCourseFromPlanButton();
          } else {
            _openTab(idx);
          }
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            selectedIcon: Icon(Icons.home),
            label: 'Home',
          ),
          NavigationDestination(
            icon: Icon(Icons.assignment_outlined),
            selectedIcon: Icon(Icons.assignment),
            label: 'Plan',
          ),
          NavigationDestination(
            icon: Icon(Icons.school_outlined),
            selectedIcon: Icon(Icons.school),
            label: 'Course',
          ),
        ],
      ),
    );
  }

  Widget _buildHomeView(
    BuildContext context,
    int completedCount,
    int activeCount,
  ) {
    final colors = Theme.of(context).colorScheme;

    return SingleChildScrollView(
      padding: const EdgeInsets.all(20),
      child: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 820),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Container(
                padding: const EdgeInsets.all(24),
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.circular(20),
                  gradient: LinearGradient(
                    colors: [colors.primary, colors.tertiary],
                    begin: Alignment.topLeft,
                    end: Alignment.bottomRight,
                  ),
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    const Text(
                      'እንኳን ደህና መጡ!',
                      style: TextStyle(
                        fontSize: 28,
                        fontWeight: FontWeight.bold,
                        color: Colors.white,
                      ),
                    ),
                    const SizedBox(height: 8),
                    const Text(
                      'የCourse ዓይነት ይምረጡ ወይም በቀጥታ ወደ Plan በመሄድ ዕቅዶችዎን ያስቀምጡ።',
                      style: TextStyle(fontSize: 15, color: Colors.white70),
                    ),
                    const SizedBox(height: 18),
                    Wrap(
                      spacing: 12,
                      runSpacing: 10,
                      children: [
                        FilledButton.icon(
                          style: FilledButton.styleFrom(
                            backgroundColor: Colors.white,
                            foregroundColor: colors.primary,
                          ),
                          onPressed: () => _openTab(1),
                          icon: const Icon(Icons.assignment),
                          label: const Text('ወደ Plan ይሂዱ'),
                        ),
                        OutlinedButton.icon(
                          style: OutlinedButton.styleFrom(
                            foregroundColor: Colors.white,
                            side: const BorderSide(color: Colors.white70),
                          ),
                          onPressed: _openCourseFromPlanButton,
                          icon: const Icon(Icons.school),
                          label: const Text('ወደ Course ይሂዱ'),
                        ),
                        FilledButton.tonalIcon(
                          style: FilledButton.styleFrom(
                            backgroundColor: colors.primaryContainer,
                            foregroundColor: colors.onPrimaryContainer,
                          ),
                          onPressed: () =>
                              _openWeeklyLessonInCourse(_weeklyLessons.first),
                          icon: const Icon(Icons.calendar_view_week),
                          label: const Text('Weekly Lesson'),
                        ),
                        FilledButton.tonalIcon(
                          style: FilledButton.styleFrom(
                            backgroundColor: colors.secondaryContainer,
                            foregroundColor: colors.onSecondaryContainer,
                          ),
                          onPressed: () =>
                              _openMonthlyLessonInCourse(_monthlyLessons.first),
                          icon: const Icon(Icons.calendar_month),
                          label: const Text('Monthly Lesson'),
                        ),
                      ],
                    ),
                  ],
                ),
              ),
              const SizedBox(height: 20),
              Card(
                color: colors.secondaryContainer.withValues(alpha: 0.45),
                child: Padding(
                  padding: const EdgeInsets.all(16),
                  child: Row(
                    mainAxisAlignment: MainAxisAlignment.spaceAround,
                    children: [
                      _StatBox(label: 'ጠቅላላ ዕቅድ', value: '${_plans.length}'),
                      _StatBox(label: 'የተጠናቀቀ', value: '$completedCount'),
                      _StatBox(label: 'ቀሪ', value: '$activeCount'),
                      _StatBox(
                        label: 'Mark Result',
                        value: '$_totalSavedMarks / $_totalPossibleMarks',
                      ),
                    ],
                  ),
                ),
              ),
              const SizedBox(height: 24),
              const Text(
                'የሳምንቱ ትምህርት (Weekly Lessons)',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 12),
              ..._weeklyLessons.map(
                (lesson) => _buildWeeklyLessonCard(context, lesson),
              ),
              const SizedBox(height: 24),
              const Text(
                'የወሩ ትምህርት (Monthly Lessons)',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 12),
              ..._monthlyLessons.map(
                (lesson) => _buildMonthlyLessonCard(context, lesson),
              ),
              const SizedBox(height: 24),
              const Text(
                'የCourse ዓይነቶች (Course Types)',
                style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold),
              ),
              const SizedBox(height: 12),
              ..._courses.map((course) => _buildCourseCard(context, course)),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildWeeklyLessonCard(BuildContext context, WeeklyLesson lesson) {
    final colors = Theme.of(context).colorScheme;

    return Card(
      margin: const EdgeInsets.only(bottom: 10),
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(14),
        side: BorderSide(color: colors.outlineVariant),
      ),
      child: ListTile(
        contentPadding: const EdgeInsets.symmetric(
          horizontal: 16,
          vertical: 8,
        ),
        leading: CircleAvatar(
          backgroundColor: colors.primaryContainer,
          child: Text(
            lesson.dayName,
            style: TextStyle(
              fontWeight: FontWeight.bold,
              fontSize: 12,
              color: colors.primary,
            ),
          ),
        ),
        title: Text(
          lesson.lessonTitle,
          style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15.5),
        ),
        subtitle: Padding(
          padding: const EdgeInsets.only(top: 4),
          child: Text('${lesson.topicSummary}  •  ${lesson.courseTitle}'),
        ),
        trailing: FilledButton.tonal(
          onPressed: () => _openWeeklyLessonInCourse(lesson),
          child: const Text('Course'),
        ),
        onTap: () => _openWeeklyLessonInCourse(lesson),
      ),
    );
  }

  Widget _buildMonthlyLessonCard(BuildContext context, MonthlyLesson lesson) {
    final colors = Theme.of(context).colorScheme;

    return Card(
      margin: const EdgeInsets.only(bottom: 10),
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(14),
        side: BorderSide(color: colors.outlineVariant),
      ),
      child: ListTile(
        contentPadding: const EdgeInsets.symmetric(
          horizontal: 16,
          vertical: 8,
        ),
        leading: CircleAvatar(
          backgroundColor: colors.secondaryContainer,
          child: Text(
            lesson.weekLabel,
            textAlign: TextAlign.center,
            style: TextStyle(
              fontWeight: FontWeight.bold,
              fontSize: 10.5,
              color: colors.onSecondaryContainer,
            ),
          ),
        ),
        title: Text(
          lesson.lessonTitle,
          style: const TextStyle(fontWeight: FontWeight.bold, fontSize: 15.5),
        ),
        subtitle: Padding(
          padding: const EdgeInsets.only(top: 4),
          child: Text('${lesson.topicSummary}  •  ${lesson.courseTitle}'),
        ),
        trailing: FilledButton.tonal(
          onPressed: () => _openMonthlyLessonInCourse(lesson),
          child: const Text('Course'),
        ),
        onTap: () => _openMonthlyLessonInCourse(lesson),
      ),
    );
  }

  Widget _buildClassWorkSection(BuildContext context, CourseType course) {
    final colors = Theme.of(context).colorScheme;
    final savedMark = _savedMarks[course.title];

    return Card(
      elevation: 1,
      color: colors.secondaryContainer.withValues(alpha: 0.35),
      child: Padding(
        padding: const EdgeInsets.all(18),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            const Row(
              children: [
                Icon(Icons.edit_note),
                SizedBox(width: 8),
                Text(
                  'Class Work',
                  style: TextStyle(
                    fontSize: 18,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
            if (savedMark != null) ...[
              const SizedBox(height: 8),
              Text(
                'Auto Saved Mark፡ $savedMark / ${course.classWork.length}',
                style: TextStyle(
                  fontWeight: FontWeight.bold,
                  fontSize: 15,
                  color: colors.primary,
                ),
              ),
            ],
            const SizedBox(height: 12),
            ...course.classWork.asMap().entries.map((entry) {
              final qIndex = entry.key;
              final item = entry.value;
              final key = '${course.title}_$qIndex';
              final chosenOption = _selectedAnswers[key];
              final isAnswered = chosenOption != null;

              return Padding(
                padding: const EdgeInsets.only(bottom: 16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text(
                      '${qIndex + 1}. ${item.question}',
                      style: const TextStyle(
                        fontWeight: FontWeight.w600,
                        fontSize: 15,
                      ),
                    ),
                    const SizedBox(height: 8),
                    Wrap(
                      spacing: 8,
                      runSpacing: 8,
                      children: item.options.asMap().entries.map((optEntry) {
                        final optIdx = optEntry.key;
                        final optLabel = optEntry.value;
                        return ChoiceChip(
                          label: Text(optLabel),
                          selected: chosenOption == optIdx,
                          // አንድ ጊዜ ብቻ እንዲመረጥና ወዲያውኑ Auto Save እንዲያደርግ
                          onSelected: isAnswered
                              ? null
                              : (_) => _onSelectOptionAndAutoSave(
                                    course,
                                    key,
                                    optIdx,
                                  ),
                        );
                      }).toList(),
                    ),
                    if (isAnswered) ...[
                      const SizedBox(height: 8),
                      Text(
                        'መልስ፡ ${item.correctAnswer}',
                        style: TextStyle(
                          fontWeight: FontWeight.bold,
                          color: colors.primary,
                        ),
                      ),
                    ],
                  ],
                ),
              );
            }),
          ],
        ),
      ),
    );
  }

  // በ Plan የመረጡት ዕቅድ/ኮርስ ብቻ በ Course ገጽ ይታያል
  Widget _buildSelectedCourseOnlyView(BuildContext context) {
    final colors = Theme.of(context).colorScheme;
    final chosenPlan = _selectedPlanForCourse;

    if (chosenPlan == null) {
      return Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'በ Plan ውስጥ የተመረጠ ዕቅድ/ኮርስ የለም።',
                style: TextStyle(fontSize: 17, fontWeight: FontWeight.w500),
              ),
              const SizedBox(height: 16),
              FilledButton.icon(
                onPressed: () => _openTab(1),
                icon: const Icon(Icons.arrow_back),
                label: const Text('ወደ Plan ይሂዱ'),
              ),
            ],
          ),
        ),
      );
    }

    final CourseType? matchedCourse = _matchCourseForPlan(chosenPlan);
    final savedMark =
        matchedCourse != null ? _savedMarks[matchedCourse.title] : null;

    return SingleChildScrollView(
      padding: const EdgeInsets.all(20),
      child: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 780),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  const Text(
                    'የመረጡት ብቻ (Selected in Plan)',
                    style: TextStyle(fontSize: 21, fontWeight: FontWeight.bold),
                  ),
                  TextButton.icon(
                    onPressed: () => _openTab(1),
                    icon: const Icon(Icons.arrow_back),
                    label: const Text('ወደ Plan ተመለስ'),
                  ),
                ],
              ),
              const SizedBox(height: 14),
              Card(
                elevation: 2,
                color: colors.surfaceContainerLow,
                child: Padding(
                  padding: const EdgeInsets.all(20),
                  child: Column(
                    crossAxisAlignment: CrossAxisAlignment.start,
                    children: [
                      Row(
                        children: [
                          CircleAvatar(
                            backgroundColor: colors.primaryContainer,
                            child: Icon(
                              matchedCourse?.icon ?? Icons.assignment_turned_in,
                              color: colors.primary,
                            ),
                          ),
                          const SizedBox(width: 12),
                          Expanded(
                            child: Column(
                              crossAxisAlignment: CrossAxisAlignment.start,
                              children: [
                                Text(
                                  matchedCourse?.title ?? chosenPlan.title,
                                  style: const TextStyle(
                                    fontSize: 19,
                                    fontWeight: FontWeight.bold,
                                  ),
                                ),
                                Text(
                                  'ዕቅድ፡ ${chosenPlan.title}',
                                  style: TextStyle(
                                    color: colors.primary,
                                    fontWeight: FontWeight.w500,
                                  ),
                                ),
                              ],
                            ),
                          ),
                        ],
                      ),
                      const SizedBox(height: 10),
                      Text(
                        _buildDateAndTimeText(context, chosenPlan),
                        style: TextStyle(color: colors.onSurfaceVariant),
                      ),
                      if (matchedCourse != null && savedMark != null) ...[
                        const SizedBox(height: 8),
                        Text(
                          'Mark Result፡ $savedMark / ${matchedCourse.classWork.length}',
                          style: TextStyle(
                            fontWeight: FontWeight.bold,
                            color: colors.primary,
                          ),
                        ),
                      ],
                      const Divider(height: 24),
                      Text(
                        matchedCourse?.contentText ??
                            'ለዕቅድ "${chosenPlan.title}" የተመረጠ የመማሪያ ማስታወሻ：\n\n'
                                '• ምድብ፡ ${chosenPlan.category}\n'
                                '• ${_buildDateAndTimeText(context, chosenPlan)}\n'
                                '• ሁኔታ፡ ${chosenPlan.isDone ? "የተጠናቀቀ" : "በሂደት ላይ"}',
                        style: const TextStyle(fontSize: 15.5, height: 1.6),
                      ),
                    ],
                  ),
                ),
              ),
              if (matchedCourse != null) ...[
                const SizedBox(height: 18),
                _buildClassWorkSection(context, matchedCourse),
              ],
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildCourseCard(BuildContext context, CourseType course) {
    final colors = Theme.of(context).colorScheme;
    final isSelected = _selectedCourseTitle == course.title;
    final savedMark = _savedMarks[course.title];

    return Card(
      margin: const EdgeInsets.only(bottom: 12),
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(14),
        side: BorderSide(
          color: isSelected ? colors.primary : colors.outlineVariant,
          width: isSelected ? 2 : 1,
        ),
      ),
      child: ListTile(
        contentPadding: const EdgeInsets.symmetric(
          horizontal: 16,
          vertical: 10,
        ),
        leading: CircleAvatar(
          backgroundColor: colors.primaryContainer,
          child: Icon(course.icon, color: colors.primary),
        ),
        title: Row(
          children: [
            Expanded(
              child: Text(
                course.title,
                style: const TextStyle(
                  fontWeight: FontWeight.bold,
                  fontSize: 16,
                ),
              ),
            ),
            const SizedBox(width: 8),
            if (savedMark != null) ...[
              Chip(
                label: Text('Mark: $savedMark/${course.classWork.length}'),
                visualDensity: VisualDensity.compact,
              ),
              const SizedBox(width: 6),
            ],
            Chip(
              label: Text(course.level),
              visualDensity: VisualDensity.compact,
            ),
          ],
        ),
        subtitle: Padding(
          padding: const EdgeInsets.only(top: 6),
          child: Text(course.subtitle),
        ),
        trailing: FilledButton.tonal(
          onPressed: () => _selectCourseAndGoPlan(course),
          child: const Text('ምረጥ'),
        ),
      ),
    );
  }

  Widget _buildPlanView(
    BuildContext context,
    int completedCount,
    int activeCount,
  ) {
    final colors = Theme.of(context).colorScheme;
    final visiblePlans = _filteredPlans;

    return Column(
      children: [
        Padding(
          padding: const EdgeInsets.fromLTRB(16, 16, 16, 8),
          child: Card(
            color: colors.secondaryContainer.withValues(alpha: 0.45),
            child: Padding(
              padding: const EdgeInsets.all(14),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.spaceAround,
                children: [
                  _StatBox(label: 'ጠቅላላ ዕቅድ', value: '${_plans.length}'),
                  _StatBox(label: 'የተጠናቀቀ', value: '$completedCount'),
                  _StatBox(label: 'ቀሪ', value: '$activeCount'),
                ],
              ),
            ),
          ),
        ),
        Padding(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
          child: Wrap(
            spacing: 8,
            runSpacing: 8,
            alignment: WrapAlignment.spaceBetween,
            crossAxisAlignment: WrapCrossAlignment.center,
            children: [
              const Text(
                'ዕቅዶችዎን ያስቀምጡ',
                style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
              ),
              Wrap(
                spacing: 8,
                children: [
                  FilledButton.tonalIcon(
                    onPressed: _speakPlans,
                    icon: const Icon(Icons.volume_up, size: 18),
                    label: const Text('Plan አንብብ'),
                  ),
                  if (_isSpeaking)
                    OutlinedButton.icon(
                      onPressed: _stopSpeaking,
                      icon: const Icon(Icons.stop, size: 18),
                      label: const Text('አቁም'),
                    ),
                  OutlinedButton.icon(
                    onPressed: _openCourseFromPlanButton,
                    icon: const Icon(Icons.school, size: 18),
                    label: const Text('ወደ Course ይሂዱ'),
                  ),
                ],
              ),
            ],
          ),
        ),
        Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            children: [
              Row(
                children: [
                  Expanded(
                    child: TextField(
                      controller: _planController,
                      decoration: const InputDecoration(
                        labelText: 'አዲስ ዕቅድ ያስገቡ...',
                        hintText: 'ለምሳሌ፡ ሪፖርት ማጠናቀቅ',
                        border: OutlineInputBorder(),
                      ),
                      onSubmitted: (_) => _addPlan(),
                    ),
                  ),
                  const SizedBox(width: 10),
                  FilledButton.icon(
                    onPressed: _addPlan,
                    icon: const Icon(Icons.add),
                    label: const Text('ጨምር'),
                  ),
                ],
              ),
              const SizedBox(height: 12),
              Row(
                children: [
                  const Text(
                    'ምድብ፡ ',
                    style: TextStyle(fontWeight: FontWeight.bold),
                  ),
                  const SizedBox(width: 8),
                  Expanded(
                    child: Wrap(
                      spacing: 8,
                      runSpacing: 6,
                      children: _categories.map((category) {
                        return ChoiceChip(
                          label: Text(category),
                          selected: _selectedCategory == category,
                          onSelected: (_) {
                            setState(() => _selectedCategory = category);
                          },
                        );
                      }).toList(),
                    ),
                  ),
                ],
              ),
              const SizedBox(height: 12),
              Wrap(
                spacing: 10,
                runSpacing: 8,
                crossAxisAlignment: WrapCrossAlignment.center,
                children: [
                  OutlinedButton.icon(
                    onPressed: _pickDate,
                    icon: const Icon(Icons.calendar_today, size: 18),
                    label: Text(
                      _selectedDate == null
                          ? 'ቀን ይምረጡ'
                          : 'ቀን፡ ${_formatDate(_selectedDate!)}',
                    ),
                  ),
                  if (_selectedDate != null)
                    IconButton(
                      icon: const Icon(Icons.close, size: 18),
                      tooltip: 'ቀን ሰርዝ',
                      onPressed: () => setState(() => _selectedDate = null),
                    ),
                  OutlinedButton.icon(
                    onPressed: _pickTime,
                    icon: const Icon(Icons.access_time, size: 18),
                    label: Text(
                      _selectedTime == null
                          ? 'ሰዓት ይምረጡ'
                          : 'ሰዓት፡ ${_formatTime(context, _selectedTime!)}',
                    ),
                  ),
                  if (_selectedTime != null)
                    IconButton(
                      icon: const Icon(Icons.close, size: 18),
                      tooltip: 'ሰዓት ሰርዝ',
                      onPressed: () => setState(() => _selectedTime = null),
                    ),
                ],
              ),
            ],
          ),
        ),
        Padding(
          padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 4),
          child: SingleChildScrollView(
            scrollDirection: Axis.horizontal,
            child: SegmentedButton<PlanFilter>(
              segments: [
                ButtonSegment(
                  value: PlanFilter.all,
                  label: Text('ሁሉም (${_plans.length})'),
                  icon: const Icon(Icons.list),
                ),
                ButtonSegment(
                  value: PlanFilter.active,
                  label: Text('ቀሪ ($activeCount)'),
                  icon: const Icon(Icons.pending_actions),
                ),
                ButtonSegment(
                  value: PlanFilter.completed,
                  label: Text('የተጠናቀቀ ($completedCount)'),
                  icon: const Icon(Icons.check_circle_outline),
                ),
              ],
              selected: {_currentFilter},
              onSelectionChanged: (selection) {
                setState(() => _currentFilter = selection.first);
              },
            ),
          ),
        ),
        const SizedBox(height: 8),
        const Divider(height: 1),
        Expanded(
          child: visiblePlans.isEmpty
              ? Center(
                  child: Text(
                    _currentFilter == PlanFilter.completed
                        ? 'ገና የተጠናቀቀ ዕቅድ የለም።'
                        : _currentFilter == PlanFilter.active
                            ? 'ምንም ቀሪ ዕቅድ የለም — ሁሉም ተጠናቀዋል!'
                            : 'ምንም የተመዘገበ ዕቅድ የለም። ከላይ አዲስ ዕቅድ ያክሉ!',
                    style: const TextStyle(fontSize: 16),
                  ),
                )
              : ListView.builder(
                  itemCount: visiblePlans.length,
                  itemBuilder: (context, index) {
                    final plan = visiblePlans[index];
                    final isSelected = _selectedPlanForCourse == plan;
                    return Card(
                      margin: const EdgeInsets.symmetric(
                        horizontal: 16,
                        vertical: 6,
                      ),
                      shape: RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(12),
                        side: BorderSide(
                          color: isSelected
                              ? colors.primary
                              : colors.outlineVariant,
                          width: isSelected ? 2 : 1,
                        ),
                      ),
                      child: ListTile(
                        leading: Checkbox(
                          value: plan.isDone,
                          onChanged: (_) => _togglePlan(plan),
                        ),
                        title: Text(
                          plan.title,
                          style: TextStyle(
                            decoration: plan.isDone
                                ? TextDecoration.lineThrough
                                : TextDecoration.none,
                            color: plan.isDone ? Colors.grey : null,
                            fontWeight: FontWeight.w500,
                          ),
                        ),
                        subtitle: Padding(
                          padding: const EdgeInsets.only(top: 4),
                          child: Text(_buildDateAndTimeText(context, plan)),
                        ),
                        onTap: () => _openPlanItemInCourse(plan),
                        trailing: Row(
                          mainAxisSize: MainAxisSize.min,
                          children: [
                            TextButton(
                              onPressed: () => _openPlanItemInCourse(plan),
                              child: const Text('Course'),
                            ),
                            IconButton(
                              icon: const Icon(
                                Icons.delete_outline,
                                color: Colors.red,
                              ),
                              tooltip: 'ሰርዝ',
                              onPressed: () => _deletePlan(plan),
                            ),
                          ],
                        ),
                      ),
                    );
                  },
                ),
        ),
      ],
    );
  }
}

class _StatBox extends StatelessWidget {
  const _StatBox({required this.label, required this.value});

  final String label;
  final String value;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text(
          value,
          style: TextStyle(
            fontSize: 22,
            fontWeight: FontWeight.bold,
            color: Theme.of(context).colorScheme.primary,
          ),
        ),
        Text(label, style: const TextStyle(fontSize: 13)),
      ],
    );
  }
}
