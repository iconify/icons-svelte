<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j72_zi9dv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j72_zi9dv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:numba-logo" {...props}></Icon>
