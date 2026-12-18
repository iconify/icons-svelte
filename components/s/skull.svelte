<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/iig83acld.css';
import '../../css/l/lrh2e1xmk.css';
import '../../css/l/lara4obpp.css';
import '../../css/l/li2tcobwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iig83acld"/><circle class="lrh2e1xmk"/><circle class="lara4obpp"/><path class="li2tcobwy"/><line x1="10.5" x2="10.5" y1="18" y2="21"/><line x1="13.5" x2="13.5" y1="18" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:skull" {...props}></Icon>
