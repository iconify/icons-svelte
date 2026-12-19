<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k3nid3p5x.css';
import '../../css/p/pu_mqvbnu.css';
import '../../css/a/ajz0m05lr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k3nid3p5x"/><path class="pu_mqvbnu"/><path class="ajz0m05lr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-favorite-2-outline" {...props}></Icon>
