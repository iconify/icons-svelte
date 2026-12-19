<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhu8xccup.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhu8xccup"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-connect-left" {...props}></Icon>
