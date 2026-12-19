<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s654bac_a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s654bac_a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-right-xs" {...props}></Icon>
