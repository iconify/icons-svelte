<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx-b_wn-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx-b_wn-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-out-down-right-s" {...props}></Icon>
