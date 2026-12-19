<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/inxg9z1if.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="inxg9z1if"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-yesterday" {...props}></Icon>
