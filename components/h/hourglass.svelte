<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwy0ezbul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwy0ezbul"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hourglass" {...props}></Icon>
