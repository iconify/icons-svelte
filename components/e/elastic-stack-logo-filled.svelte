<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mr8fu-b2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mr8fu-b2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elastic-stack-logo-filled" {...props}></Icon>
