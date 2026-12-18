<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/t/ti369_cwe.css';
import '../../css/a/ad8y5tblq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ti369_cwe"/><line x1="9" x2="9" y1="4" y2="17.5"/><path class="ad8y5tblq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:map-download" {...props}></Icon>
