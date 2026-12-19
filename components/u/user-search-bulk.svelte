<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/z09_jkr6y.css';
import '../../css/r/roeckn8rd.css';
import '../../css/g/g4f7pz42g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="z09_jkr6y"/><path class="roeckn8rd"/><path class="g4f7pz42g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:user-search-bulk" {...props}></Icon>
