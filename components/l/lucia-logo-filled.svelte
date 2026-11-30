<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vh6jr_4ou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vh6jr_4ou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lucia-logo-filled" {...props}></Icon>
