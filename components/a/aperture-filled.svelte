<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xok-vu86x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xok-vu86x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:aperture-filled" {...props}></Icon>
