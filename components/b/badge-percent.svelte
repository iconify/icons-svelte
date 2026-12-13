<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rf377qkme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rf377qkme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:badge-percent" {...props}></Icon>
