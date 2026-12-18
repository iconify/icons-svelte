<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1g1kpbaz.css';
import '../../css/b/bczl-sbct.css';
import '../../css/o/okuoknbrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b1g1kpbaz"/><path class="bczl-sbct"/><line x1="6.25" x2="17.75" y1="12.5" y2="12.5"/><path class="okuoknbrh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:basketball-hoop" {...props}></Icon>
