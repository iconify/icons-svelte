<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kct8r2vcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kct8r2vcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:badge-alert" {...props}></Icon>
