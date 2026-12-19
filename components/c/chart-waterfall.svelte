<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mcy06ccyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mcy06ccyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-waterfall" {...props}></Icon>
