<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abk22bbxd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abk22bbxd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-cross-line-left" {...props}></Icon>
