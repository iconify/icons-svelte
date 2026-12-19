<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rr2v1dm-c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rr2v1dm-c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-right-angle-double-bracket" {...props}></Icon>
