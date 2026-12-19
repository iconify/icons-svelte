<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uf_uq8mbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uf_uq8mbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:icon-ai" {...props}></Icon>
