<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vb0owj15o.css';
import '../../css/l/lsqjti3ii.css';
import '../../css/n/nf145y9kv.css';
import '../../css/n/na089c1zs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vb0owj15o"/><path class="lsqjti3ii"/><rect class="nf145y9kv"/><path class="na089c1zs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:encryption" {...props}></Icon>
