<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wmg5npomu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":206.743,"height":38.483};
const content = `<path class="wmg5npomu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:major-league-soccer" {...props}></Icon>
