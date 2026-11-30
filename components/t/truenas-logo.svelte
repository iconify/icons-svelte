<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oapvppbjq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oapvppbjq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:truenas-logo" {...props}></Icon>
