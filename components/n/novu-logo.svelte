<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rycz3zbym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rycz3zbym"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:novu-logo" {...props}></Icon>
