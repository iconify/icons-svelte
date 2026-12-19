<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/it4eh0pmg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="it4eh0pmg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:menu-fold" {...props}></Icon>
