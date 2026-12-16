<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c3lx3sb8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c3lx3sb8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:wave-lines" {...props}></Icon>
