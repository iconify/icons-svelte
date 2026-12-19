<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/o5rihubfz.css';
import '../../css/o/o5m5ppvmj.css';
import '../../css/u/u5wxm67-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="o5rihubfz"/><path class="o5m5ppvmj"/><path class="u5wxm67-j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-horizontal-2-outline" {...props}></Icon>
