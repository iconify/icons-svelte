<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cbmi5lcmf.css';
import '../../css/q/qnuxru5vw.css';
import '../../css/o/oog5-uwbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cbmi5lcmf"/><path class="qnuxru5vw"/><path class="oog5-uwbe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:teacher-twotone" {...props}></Icon>
