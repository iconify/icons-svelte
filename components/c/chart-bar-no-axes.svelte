<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uxm74urcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uxm74urcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-bar-no-axes" {...props}></Icon>
