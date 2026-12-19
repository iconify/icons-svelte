<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0es8g31e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0es8g31e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-outline" {...props}></Icon>
