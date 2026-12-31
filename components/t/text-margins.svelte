<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sy_wg1brs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sy_wg1brs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:text-margins" {...props}></Icon>
