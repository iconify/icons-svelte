<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fi7nisbvs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fi7nisbvs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gtk-logo" {...props}></Icon>
