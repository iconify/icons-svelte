<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z_0q1g2an.css';
import '../../css/x/xnlxzbcop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z_0q1g2an"/><line x1="5" x2="19" y1="10" y2="10"/><path class="xnlxzbcop"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:globe-pin" {...props}></Icon>
