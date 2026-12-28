<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/it_8ufy5d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":207,"height":207};
const content = `<path class="it_8ufy5d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:antigravity-google" {...props}></Icon>
