<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/porpps_7c.css';
import '../../css/q/qi-wfdbpm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="porpps_7c"/><path class="qi-wfdbpm"/><line x1="12" x2="12" y1="16.75" y2="21.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cotton" {...props}></Icon>
