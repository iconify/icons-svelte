<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t700l_v5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t700l_v5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:phone-off" {...props}></Icon>
