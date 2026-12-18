<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f2hyaab2l.css';
import '../../css/m/m-6tq_x6h.css';
import '../../css/s/swrdq6bld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="f2hyaab2l"/><circle class="m-6tq_x6h"/><line x1="6.5" x2="6.5" y1="7.75" y2="21"/><path class="swrdq6bld"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:git-merge" {...props}></Icon>
