<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zwsighbpn.css';
import '../../css/c/c_c8skher.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zwsighbpn"/><line x1="12" x2="12" y1="9.75" y2="18.5"/><path class="c_c8skher"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:flour" {...props}></Icon>
