<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tsgxu1b4y.css';
import '../../css/x/xbd0g1shf.css';
import '../../css/j/jgwjrgqxv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tsgxu1b4y"><path class="xbd0g1shf"/><path class="jgwjrgqxv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:eraser" {...props}></Icon>
