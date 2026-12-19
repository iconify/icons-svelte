<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tn3pbqbrs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tn3pbqbrs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-time" {...props}></Icon>
