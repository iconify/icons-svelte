<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/j/jtq-0-bgy.css';
import '../../css/h/hqecb7trl.css';
import '../../css/p/peiq2hfxm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><path class="jtq-0-bgy"/><path class="hqecb7trl"/><circle class="peiq2hfxm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mesh-gradient" {...props}></Icon>
