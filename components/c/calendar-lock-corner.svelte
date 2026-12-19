<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dghc0nbte.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dghc0nbte"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:calendar-lock-corner" {...props}></Icon>
