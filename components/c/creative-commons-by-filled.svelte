<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i0aw7j8my.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i0aw7j8my"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:creative-commons-by-filled" {...props}></Icon>
