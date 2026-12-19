<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sxmcf5bnd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sxmcf5bnd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:lock-key" {...props}></Icon>
