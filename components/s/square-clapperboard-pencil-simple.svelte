<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l11g_sbxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l11g_sbxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-clapperboard-pencil-simple" {...props}></Icon>
