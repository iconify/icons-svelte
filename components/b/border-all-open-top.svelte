<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvgonyb1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvgonyb1e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:border-all-open-top" {...props}></Icon>
