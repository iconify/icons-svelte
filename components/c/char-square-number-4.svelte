<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pxvhtjb6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pxvhtjb6y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-number-4" {...props}></Icon>
