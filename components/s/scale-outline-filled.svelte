<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u6j1tob4w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u6j1tob4w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:scale-outline-filled" {...props}></Icon>
