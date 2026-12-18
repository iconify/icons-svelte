<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dojni1e9r.css';
import '../../css/m/m4lv02fvg.css';
import '../../css/k/k5cuun4bu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dojni1e9r"/><path class="m4lv02fvg"/><circle class="k5cuun4bu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:quick-view" {...props}></Icon>
