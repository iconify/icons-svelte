<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9p8-sb7d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9p8-sb7d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-d" {...props}></Icon>
