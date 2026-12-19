<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gakpt7l2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gakpt7l2b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-text" {...props}></Icon>
