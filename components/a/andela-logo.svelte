<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dwfn6kdrh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dwfn6kdrh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:andela-logo" {...props}></Icon>
