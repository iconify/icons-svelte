<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uhar3lb7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uhar3lb7i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:pentagon-number-8-filled" {...props}></Icon>
