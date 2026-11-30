<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ef-x652lf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ef-x652lf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:contabo-logo" {...props}></Icon>
