<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-ojhnfkp.css';
import '../../css/o/okzbjbcfv.css';
import '../../css/e/e582f1u6a.css';
import '../../css/g/gc1ic58dj.css';
import '../../css/m/md34l6b5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="j-ojhnfkp"/><path class="okzbjbcfv"/><path class="e582f1u6a"/><path class="gc1ic58dj"/><path class="md34l6b5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:wagtail-wordmark" {...props}></Icon>
