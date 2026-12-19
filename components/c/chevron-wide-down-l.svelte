<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wv36j2pfs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wv36j2pfs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-wide-down-l" {...props}></Icon>
