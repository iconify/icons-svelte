<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/evnnv8bsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="evnnv8bsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drawer-2" {...props}></Icon>
