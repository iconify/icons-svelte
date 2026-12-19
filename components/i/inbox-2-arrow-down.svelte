<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vjw_p2qjr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vjw_p2qjr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:inbox-2-arrow-down" {...props}></Icon>
