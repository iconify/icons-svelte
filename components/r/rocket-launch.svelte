<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tc0y0112a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tc0y0112a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rocket-launch" {...props}></Icon>
