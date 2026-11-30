<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1ida19wo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n1ida19wo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:replicate-logo" {...props}></Icon>
