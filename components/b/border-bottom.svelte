<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wc36dtb_y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wc36dtb_y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-bottom" {...props}></Icon>
