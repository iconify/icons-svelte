<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c4dcclb6q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c4dcclb6q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-c" {...props}></Icon>
