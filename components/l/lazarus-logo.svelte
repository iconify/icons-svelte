<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oa6i6mbag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oa6i6mbag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lazarus-logo" {...props}></Icon>
