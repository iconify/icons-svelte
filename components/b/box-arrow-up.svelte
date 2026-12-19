<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i36zn_u8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i36zn_u8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:box-arrow-up" {...props}></Icon>
