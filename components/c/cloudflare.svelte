<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwsxe8b3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="fwsxe8b3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-icon-theme:cloudflare" {...props}></Icon>
