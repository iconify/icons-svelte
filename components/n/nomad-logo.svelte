<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7v68eisr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z7v68eisr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nomad-logo" {...props}></Icon>
