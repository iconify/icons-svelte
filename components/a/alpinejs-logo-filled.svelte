<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjbv9x1dk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rjbv9x1dk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:alpinejs-logo-filled" {...props}></Icon>
