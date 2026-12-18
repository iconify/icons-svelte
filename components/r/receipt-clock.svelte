<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/i46glybkh.css';
import '../../css/y/y1hqxe2wp.css';
import '../../css/a/am7e-zb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i46glybkh"/><line x1="8.5" x2="15.5" y1="8" y2="8"/><path class="y1hqxe2wp"/><path class="am7e-zb7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:receipt-clock" {...props}></Icon>
