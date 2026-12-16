<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tiuogsbvr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tiuogsbvr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-treemap-gloss" {...props}></Icon>
