<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yozb_ixex.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yozb_ixex"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ship-wheel" {...props}></Icon>
