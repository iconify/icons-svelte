<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g0tkmub1a.css';
import '../../css/q/qeo54vioc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="g0tkmub1a"/><path class="qeo54vioc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:googleanalytics" {...props}></Icon>
