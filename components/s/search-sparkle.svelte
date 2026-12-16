<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s4pfo2bjn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s4pfo2bjn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:search-sparkle" {...props}></Icon>
