<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e2xgs4bwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e2xgs4bwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tags-chevron-up-filled" {...props}></Icon>
