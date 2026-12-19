<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ewhwmebwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ewhwmebwp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-twotone" {...props}></Icon>
