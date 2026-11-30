<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rnq061bee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rnq061bee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openwrt-logo" {...props}></Icon>
