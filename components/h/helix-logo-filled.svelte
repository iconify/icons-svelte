<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o1v1n8bqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o1v1n8bqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:helix-logo-filled" {...props}></Icon>
