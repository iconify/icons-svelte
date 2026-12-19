<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xfhnzbbas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xfhnzbbas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-node-2" {...props}></Icon>
