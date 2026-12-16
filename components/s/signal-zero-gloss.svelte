<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/erafydg9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="erafydg9m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:signal-zero-gloss" {...props}></Icon>
