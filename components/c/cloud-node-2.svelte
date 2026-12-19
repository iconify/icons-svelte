<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pb7ka2b8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pb7ka2b8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-node-2" {...props}></Icon>
