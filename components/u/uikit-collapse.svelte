<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjya1zb_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rjya1zb_u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-collapse" {...props}></Icon>
