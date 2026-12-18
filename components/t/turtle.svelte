<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zzbkn3b3r.css';
import '../../css/w/w-rip4ezp.css';
import '../../css/g/glno5y8bn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zzbkn3b3r"/><circle class="w-rip4ezp"/><path class="glno5y8bn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:turtle" {...props}></Icon>
