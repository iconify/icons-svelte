<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d8irik2rh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d8irik2rh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:fathom-logo-filled" {...props}></Icon>
