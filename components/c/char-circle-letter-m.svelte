<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r921r1-0u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r921r1-0u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-m" {...props}></Icon>
