<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/as-owu81z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="as-owu81z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:apple-carplay-light" {...props}></Icon>
