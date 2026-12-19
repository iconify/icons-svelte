<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/htlcqubun.css';
import '../../css/q/qdv0kkhnd.css';
import '../../css/u/u7tq85bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="htlcqubun"/><path class="qdv0kkhnd"/><path class="u7tq85bnd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bluetooth-bold" {...props}></Icon>
