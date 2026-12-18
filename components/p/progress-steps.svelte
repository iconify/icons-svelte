<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v0dnq2b7o.css';
import '../../css/h/h_tsn8bxt.css';
import '../../css/g/gradl1bjs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="v0dnq2b7o"/><circle class="h_tsn8bxt"/><circle class="gradl1bjs"/><line x1="7" x2="10" y1="12" y2="12"/><line x1="14" x2="17" y1="12" y2="12"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:progress-steps" {...props}></Icon>
