<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k13nwxbmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k13nwxbmv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mail-search" {...props}></Icon>
