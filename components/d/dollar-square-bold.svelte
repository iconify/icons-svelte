<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fbjf1ob7h.css';
import '../../css/o/opr2hobhw.css';
import '../../css/n/nta9qibrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fbjf1ob7h"/><path class="opr2hobhw"/><path class="nta9qibrp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dollar-square-bold" {...props}></Icon>
