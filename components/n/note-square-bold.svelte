<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uk7d54b5x.css';
import '../../css/u/u8f3ykb1y.css';
import '../../css/p/pq_1_zhye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uk7d54b5x"/><path class="u8f3ykb1y"/><path class="pq_1_zhye"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-square-bold" {...props}></Icon>
