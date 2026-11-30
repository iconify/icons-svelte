<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x6kzlkb1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x6kzlkb1y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dot" {...props}></Icon>
