<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i180uo2ry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i180uo2ry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:reka-ui-logo" {...props}></Icon>
