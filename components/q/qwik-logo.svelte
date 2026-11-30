<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qck1fbbfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qck1fbbfa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qwik-logo" {...props}></Icon>
