<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ivt6-ilbn.css';
import '../../css/r/rffrptalk.css';
import '../../css/g/gfgtugazh.css';
import '../../css/d/d0k9ylbon.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ivt6-ilbn"/><path class="rffrptalk"/><circle class="gfgtugazh"/><circle class="d0k9ylbon"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cauldron" {...props}></Icon>
