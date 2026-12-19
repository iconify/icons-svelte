<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zid_c0b3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zid_c0b3q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-radius-top-right" {...props}></Icon>
