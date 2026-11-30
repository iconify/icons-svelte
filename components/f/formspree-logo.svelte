<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvjjw4dpd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvjjw4dpd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:formspree-logo" {...props}></Icon>
