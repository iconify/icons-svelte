<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kj1db8boe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kj1db8boe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-left" {...props}></Icon>
