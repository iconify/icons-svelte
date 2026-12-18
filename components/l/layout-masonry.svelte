<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b5mnrzbrw.css';
import '../../css/h/h7gbzcb2h.css';
import '../../css/t/t_xufy68k.css';
import '../../css/j/jk-g0rlzl.css';
import '../../css/g/gp1728bfr.css';
import '../../css/m/mrogdybtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b5mnrzbrw"/><rect class="h7gbzcb2h"/><rect class="t_xufy68k"/><rect class="jk-g0rlzl"/><rect class="gp1728bfr"/><rect class="mrogdybtm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:layout-masonry" {...props}></Icon>
