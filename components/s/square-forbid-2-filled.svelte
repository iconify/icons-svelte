<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d_8miphzt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d_8miphzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:square-forbid-2-filled" {...props}></Icon>
