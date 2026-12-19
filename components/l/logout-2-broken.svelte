<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nw2lui83y.css';
import '../../css/u/ucypqc7cg.css';
import '../../css/z/zqfimdxwz.css';
import '../../css/f/f6-4_1-jm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nw2lui83y"/><path class="ucypqc7cg"/><path class="zqfimdxwz"/><path class="f6-4_1-jm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:logout-2-broken" {...props}></Icon>
