<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s6ard_ztx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s6ard_ztx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-h" {...props}></Icon>
