<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shg8c67xf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="shg8c67xf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:poetry-logo" {...props}></Icon>
