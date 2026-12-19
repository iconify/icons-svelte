<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cen-2-bvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cen-2-bvu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chart-network-no-axes" {...props}></Icon>
