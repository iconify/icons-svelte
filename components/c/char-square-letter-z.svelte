<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/flm0oduji.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="flm0oduji"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-z" {...props}></Icon>
