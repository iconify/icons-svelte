<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m28-eabtm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m28-eabtm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-arrow-in-down-right" {...props}></Icon>
