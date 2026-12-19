<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ctqxr5thg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ctqxr5thg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-equal" {...props}></Icon>
