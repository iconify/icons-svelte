<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nyxfnibgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nyxfnibgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:ip-address" {...props}></Icon>
