<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hjhp3wbbc.css';
import '../../css/h/hhujkfbwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="hjhp3wbbc"/><path class="hhujkfbwm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:gorm" {...props}></Icon>
