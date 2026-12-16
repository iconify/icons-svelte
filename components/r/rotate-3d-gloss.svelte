<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s-2kckq8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s-2kckq8t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rotate-3d-gloss" {...props}></Icon>
