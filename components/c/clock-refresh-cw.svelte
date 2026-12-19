<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ij6qn3w1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ij6qn3w1a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clock-refresh-cw" {...props}></Icon>
