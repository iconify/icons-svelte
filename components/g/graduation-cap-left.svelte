<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-vdknb7a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-vdknb7a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:graduation-cap-left" {...props}></Icon>
