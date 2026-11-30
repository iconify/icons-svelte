<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/ji48sd5bc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ji48sd5bc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gtk-logo-filled" {...props}></Icon>
