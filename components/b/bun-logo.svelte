<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uys38-bdp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uys38-bdp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bun-logo" {...props}></Icon>
