<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j-qzq3dqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j-qzq3dqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:reflex-logo" {...props}></Icon>
