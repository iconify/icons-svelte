<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kes9n7mgr.css';
import '../../css/k/khv3j3boq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kes9n7mgr"/><line x1="12" x2="12" y1="13" y2="20.5"/><path class="khv3j3boq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tuning-fork" {...props}></Icon>
