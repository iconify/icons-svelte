<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/otj4wr99s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="otj4wr99s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tags-chevron-right-filled" {...props}></Icon>
