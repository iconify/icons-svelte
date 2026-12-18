<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iii8zubgi.css';
import '../../css/y/ys56k67iv.css';
import '../../css/u/ukyjbcb7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iii8zubgi"/><circle class="ys56k67iv"/><circle class="ukyjbcb7j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bluetooth-connected" {...props}></Icon>
