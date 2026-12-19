<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wdt_wvb9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wdt_wvb9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-e" {...props}></Icon>
