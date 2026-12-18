<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/shvec_xgt.css';
import '../../css/o/ons53cb4g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="shvec_xgt"/><circle class="ons53cb4g"/><line x1="12" x2="12" y1="2.75" y2="5.5"/><line x1="12" x2="12" y1="18.5" y2="21.25"/><line x1="2.75" x2="5.5" y1="12" y2="12"/><line x1="18.5" x2="21.25" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:locate" {...props}></Icon>
