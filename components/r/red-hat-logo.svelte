<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pxzdw8bfg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pxzdw8bfg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:red-hat-logo" {...props}></Icon>
