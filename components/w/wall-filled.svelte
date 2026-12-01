<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/or_r5cbnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="or_r5cbnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wall-filled" {...props}></Icon>
