<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dm4w-obyf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dm4w-obyf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:red-hat-open-shift-logo" {...props}></Icon>
