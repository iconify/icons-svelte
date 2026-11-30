<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rax28z19p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rax28z19p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:a-frame-logo" {...props}></Icon>
