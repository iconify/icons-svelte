<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xh8-tob_s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xh8-tob_s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:model-context-protocol-logo" {...props}></Icon>
