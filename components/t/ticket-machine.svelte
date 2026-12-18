<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';
import '../../css/y/yqjkuqb7d.css';
import '../../css/j/ja7dg5bjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><rect class="yqjkuqb7d"/><line x1="8.5" x2="15.5" y1="14.25" y2="14.25"/><path class="ja7dg5bjc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:ticket-machine" {...props}></Icon>
