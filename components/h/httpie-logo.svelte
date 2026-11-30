<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m379dj6xf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m379dj6xf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:httpie-logo" {...props}></Icon>
