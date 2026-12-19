<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gw094l2zx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gw094l2zx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-code" {...props}></Icon>
