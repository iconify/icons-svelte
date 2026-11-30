<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hl1k4jhco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hl1k4jhco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cpp-logo-filled" {...props}></Icon>
