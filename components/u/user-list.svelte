<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wcrhhlu2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wcrhhlu2z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-list" {...props}></Icon>
