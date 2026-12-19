<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxgfr_ylo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nxgfr_ylo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-vert-tc" {...props}></Icon>
