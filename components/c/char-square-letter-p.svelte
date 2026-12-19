<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfrwx1bqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfrwx1bqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-p" {...props}></Icon>
