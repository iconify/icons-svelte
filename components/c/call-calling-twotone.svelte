<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/d/d2qqsnbjy.css';
import '../../css/r/r4_5fogar.css';
import '../../css/e/e725tiins.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="d2qqsnbjy"/><path class="r4_5fogar"/><path class="e725tiins"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-calling-twotone" {...props}></Icon>
