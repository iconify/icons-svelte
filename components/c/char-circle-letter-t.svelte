<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/js21keoky.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="js21keoky"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-t" {...props}></Icon>
