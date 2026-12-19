<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h0mputb3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h0mputb3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-i" {...props}></Icon>
