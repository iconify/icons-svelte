<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dvm3rxbta.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dvm3rxbta"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:interaction-cursor" {...props}></Icon>
